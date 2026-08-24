# Host feedback: clarify the public JSON contract

The public query facade is functionally accepted. Before promotion, revise the
public contract and tutorial to make these three points explicit:

1. `ordering` array order is sorting priority. The first item is the primary
   sort key, the second item is the first tie-break, and so on.
2. Document every public `Value` JSON variant accepted by Request inputs in this
   facade, including the unit `"None"` form and scalar forms such as
   `{"String":"2026-01"}`.
3. Document every public `Val` JSON variant that may appear in Query `bindings`.
   Explain that Request input `"None"` and `{"String":"..."}` are different
   variants of the same nominal `Value` encoding, while Query bindings use the
   separately documented `Val` encoding.

Keep physical tables, columns, aliases, joins, TypeId, and the private graph out
of the public documents. Re-run the query-surface executable checks and submit
`ent-1-query-surface.a3` again.
