---
layout: ../../layouts/NoteLayout.astro
title: Designing APIs without giant object graphs
description: How I balance resource independence, shallow representations, database work, and network overhead in API design.
category: APIS / DATA ACCESS
---

## The problem

One API design problem I've encountered repeatedly is the tendency to return an entire object graph because one consumer needs information from a related resource.

A developer starts with a useful endpoint. A related object is added to the response for convenience, then its own relationships are nested, and eventually the endpoint becomes responsible for serializing an increasingly large portion of the data model.

I've seen versions of this in Django REST Framework, with serializers nesting other serializers, and in Entity Framework applications, where increasingly deep `Include` chains pull related data into a single request.

These approaches aren't inherently wrong. The problem is allowing convenience at one call site to quietly determine the cost and shape of an endpoint used everywhere else.

The results can include larger payloads, expensive database queries, N+1 query patterns, or multiplication of rows when fetching multiple related collections. Just as importantly, seemingly unrelated model changes begin affecting an API contract that was supposed to represent one resource.

## Prefer independently accessible resources

My default is to give resources useful endpoints of their own rather than forcing clients to navigate through a parent object to reach them.

Collection responses should generally be lightweight. Detail responses can include a shallow representation of a related object when it genuinely helps the consumer. Otherwise, relationships can be represented by identifiers, with the related resource retrieved through its own endpoint.

This isn't a strict rule that every relationship must be reduced to an ID. It's a deliberate boundary: include enough context to make the response useful, without automatically traversing everything reachable from the model.

For example, an order-detail response might reasonably include a customer's ID and display name. It doesn't need to include that customer's complete order history, account settings, and every other related collection. The relationship is useful context, not a reason to serialize another entire branch of the data model.

## Make collection endpoints useful

Independent resources don't help much if clients have to issue a separate request for every related item. Replacing one oversized response with dozens of tiny requests just moves the cost elsewhere.

I prefer predictable collection and detail endpoints, with flexible filtering built into the collection endpoint. The general shape is straightforward:

```http
GET /objects/
GET /objects/42/
GET /objects/?id=1,2,3,4
GET /objects/?customer_id=1,5,8
GET /objects/?id=1,2,3,4&customer_id=1,5,8
```

Those filters let a consumer retrieve a relevant set of resources in one request rather than walking a parent object graph or requesting individual records one by one. They also make the collection endpoint useful for more than an unfiltered listing.

The filtering contract should be consistent: what multiple values mean, how filters combine, and how invalid values are handled shouldn't depend on which resource a client is querying. In Django REST Framework, the implementation can often live in normal queryset filtering, including a viewset's `get_queryset()`, rather than requiring an elaborate abstraction.

I also make room for explicit collection-level and instance-level actions when an operation doesn't fit normal CRUD. Endpoints such as `/objects/<action>/` and `/objects/42/<action>/` can be appropriate, with an HTTP method that reflects what the operation does.

The goal isn't strict adherence to a particular interpretation of REST. It's a predictable API where consumers can retrieve what they need and perform meaningful operations without navigating an unrelated hierarchy.

## Query shape still matters

Reducing response nesting is not the same thing as fixing database performance.

A shallow serializer can still produce N+1 queries if it repeatedly looks up related records. A carefully bounded nested response can be efficient if the query is designed for it.

With Django, I use tools such as `select_related`, `prefetch_related`, and filtered querysets when they fit the response. With Entity Framework, projection and deliberate handling of related collections can be preferable to materializing a full entity graph with a long chain of `Include` calls.

I also try to keep filtering and aggregation in the database instead of pulling an entire dataset into application memory and then narrowing it down. The query should return the records and fields the operation actually needs, with materialization at a deliberate boundary.

The relevant questions are practical: How many database queries does this endpoint make? How much data does it read and serialize? How many rows will a join produce? How does that change when the dataset grows?

## Don't optimize only for request count

One giant response might reduce HTTP round trips while increasing database work, serialization cost, and payload size. A collection of tiny endpoints can have the opposite problem, pushing too much orchestration and network overhead onto the client.

I don't treat either extreme as an architectural virtue.

A reasonable design balances the work performed by the database, API server, and client. Sometimes that means a shallow detail response. Sometimes it means a batched collection request. Sometimes it warrants a more specialized endpoint for a demanding view.

I prefer to make those tradeoffs based on actual consumers and measurable behavior rather than assume that fewer requests or more nesting is always better.

## The boundary is the design decision

The lesson I've taken from these systems is that serialization boundaries deserve intentional design.

An API should expose useful resources, capable collection endpoints, and clear places for specialized operations without making every client load a large, tightly coupled object graph. Keeping those boundaries explicit helps performance, but it also makes the API easier to extend and maintain as the underlying application evolves.