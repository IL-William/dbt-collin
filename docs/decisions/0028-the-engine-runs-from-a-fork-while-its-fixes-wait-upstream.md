# 0028. The engine runs from a fork while its fixes wait upstream

Date: 2026-10-10 · Status: accepted · Amends 0002

**Trigger:** read before adding a patch to the engine, before moving the pinned
revision, or before going back to a released flowscope-core.

## Context

An audit of the published lineage against the compiled SQL traced part of what
was missing to flowscope-core 0.9.0 itself rather than to collin. A long chain
of `||`, which every generated surrogate key is, tripped the engine's recursion
guard and lost its first operands. A column inside TRIM, SUBSTRING, POSITION and
a dozen other forms the parser gives their own node was never a source, and no
issue said so: about 400 edges and 163 output columns on a 3341 model project.
A `LATERAL FLATTEN` was taken for a table name.

None of these can be worked around in `engine.rs` short of reading every
expression a second time, which is the resolver 0002 decided not to write.
Upstream has no release carrying the fixes.

## Decision

flowscope-core comes from a fork, `IL-William/flowscope`, branch `collin`, pinned
in the workspace manifest to one commit. The fork holds to three rules.

- **Only patches upstream could take as they are:** fixes that apply
  unconditionally, with no option or behaviour of collin's own, each pinned by
  an invented test in the engine's own suite.
- **One commit per fix, on the release tag,** so that each can be offered alone.
- **Nothing goes upstream without William:** no pull request, no push.

The patches, in the order they are pinned:

1. A chain of binary operators is walked as a chain, so its length no longer
   counts as nesting depth.
2. A column inside a form the parser gives its own node is read: TRIM,
   SUBSTRING, POSITION, CEIL and FLOOR, AT TIME ZONE, IS DISTINCT FROM, the path
   and index accessors, COLLATE, OVERLAY and the rest.
3. `LATERAL FLATTEN` is a relation with the six columns Snowflake documents,
   VALUE and THIS derived from its input.
4. A derived table reusing the alias of another in the same statement gets a
   node of its own, where it shared the first one's.
5. A subquery a predicate reads is analysed against a node of its own and adds
   nothing to the outputs; a derived table without an alias gets a node as one
   with an alias does.
6. A wildcard's EXCLUDE, EXCEPT and RENAME are read when it is expanded.
7. A CTE reusing the name of another in the same statement gets a node of its
   own, its name scoped to its `WITH`, and a `SELECT *` with no schema infers
   its columns per node rather than per name.
8. A `LATERAL FLATTEN`'s `KEY` and `PATH` derive from its input, as `VALUE` and
   `THIS` do: for an object they are part of its content.
9. The branches of a `UNION`, an `INTERSECT` or an `EXCEPT` pair by position,
   as SQL pairs them, unless it says `BY NAME`: a later branch's columns take
   the first branch's names.
10. A wildcard's REPLACE puts the replacing expression in the column's place,
    and its ILIKE keeps the columns whose name the pattern matches.
11. A name in a select list that a source of the `FROM` is known to have is
    that column, even where an earlier item gives an alias of that name.
12. A scalar subquery in a select list is analysed against a node of its own,
    and its column feeds the item that reads it.
13. A table without an alias is known in its scope by its bare name, so a
    subquery's table shadows an outer alias of that name and a column
    qualified with the bare name is read; a `LATERAL VIEW`'s name shadows too.

When upstream releases a patch, the fork rebases onto that release and drops
it. When it has released them all, the pin goes back to a crates.io version and
the fork is left.

## Rejected

- **Working around each gap in `engine.rs`.** It would take a second reading of
  every expression the engine skips, a resolver beside the resolver, and a fix
  upstream would then be doubled.
- **Waiting for upstream.** The losses are measured and the fixes are small;
  the lineage would stay wrong in the meantime for no gain.
- **A `[patch]` pointing at a local checkout.** It builds on one machine, and CI
  runs `cargo test`.

## Consequences

The fingerprint 0007 asks for names the engine as the fork and its commit from
now on, not as a crate version.

Pinned at the first patch, the cache of the same project gains 3 edges, all
`hash`, in the one model whose key runs past the guard; nothing else moves.

Moved to the third, it gains 554 edge pairs and loses 10: parsed edges go from
93 063 to 93 569 and inferred from 8244 to 8282. 109 of the new pairs are the
columns a flattened payload is built from, in the 7 models with a
`LATERAL FLATTEN`; most of the rest are columns read inside TRIM. Columns of
trusted models with no edge go from 353 to 178. 4 edges the old gap had pinned
on the scope's first relation go to the relation the SQL names.

Seeing inside TRIM also shows reads a compile cannot back: unbacked reads go
from 1695 to 1760, and 22 hash edges over them become inferred, as 0019 has it.
One union branch whose own compile turns out to read such names falls back to
its YAML, and under 0027 a candidate known only by its YAML stands aside: 5
inferred edges of that union go with it.

Moved to the fifth, 33 models go from degraded to confirmed, a subquery in a
filter no longer adding its column to their outputs. The cache gains 94 edge
pairs and loses 5, each of the 5 a source or an output such a subquery had
made up; 35 name matches become edges with a role, and 51 reads the engine had
taken for unbacked, beside a derived table with no alias, are gone. As 0018
foresaw, two derived tables of one name no longer cross, so the plan stops
setting their compiles aside, and the 8 point in time models it had set aside
are read, each satellite's columns from that satellite. Two CTEs of one name in
nested `WITH` blocks still merge and are still set aside.

Moved to the sixth, the cache loses 16 edges and gains none: 13 made up where
`* exclude (x)` still expanded the column it excluded next to the expression
that replaced it, and 3 into columns an exclusion had removed. 11 edges take
the role their replacing expression shows.

The six patches were then merged into the fork's `master`, on top of upstream
0.9.2, and the pin moved there, to a commit tagged `collin-engine-1` so that no
rewrite of a branch can take it away. Of upstream's changes since 0.9.0 only
the MSSQL `GO` batch splitter touches the engine: the cache, `--indirect` too,
and the report of the same project are byte for byte what they were. Branch
`collin` stays.

Moved to the seventh, on `master` and tagged `collin-engine-2`, two CTEs of one
name in nested `WITH` blocks no longer merge, and 0018 stops setting their
compiles aside. On the 3507 model Snowflake project the cache, `--indirect`
too, is what it was. On Fivetran's Shopify package the 630 inferred edges of
the 23 compiles it set aside become 1303 parsed ones, and on Cal-ITP's 624
BigQuery models 500 inferred become 579 parsed. Before the plan changed, the
patch alone already moved 16 inferred Shopify edges: 0027 settles a name
several parents have by the compile's reading, and that reading no longer
crossed the two scopes.

Moved to the eighth, tagged `collin-engine-3`, the 3507 model Snowflake project
gains 402 parsed edges and loses none: 2 from a column's parsed JSON into the
key of its elements and a `CASE` reading it, and 400 into an element name in a
model that builds an array of objects out of a hundred columns and flattens it
back, one per column in each of four union branches. There the keys are
written in the SQL, the names of the columns each value came from, so the edge
says which columns the name stands for, as an `UNPIVOT`'s name column would;
sqlglot reads the same 400. Columns lost in trusted models go from 4 to none.
Cal-ITP and Shopify do not move.

Moved to the ninth, tagged `collin-engine-4`, found by lineage-library (0042),
where a second branch naming a column otherwise lost it. The 3507 model
Snowflake project does not move, cache, `--indirect` and dumps, in either of
its compiles: no union there names a column differently in two branches. On
Cal-ITP three models stop being contradicted by the warehouse and are parsed,
their unions of stars no longer adding twelve columns no table has, and four
edges and three filter reads arrive. Shopify and Jaffle Shop do not move, and
lineage-library's one mark goes.

Moved to the tenth, tagged `collin-engine-5`, for two limits lineage-library
marked: a star's REPLACE drew the replaced column as a copy of itself, and its
ILIKE expanded every column until the warehouse settled them. Neither appears
in the 3507 model Snowflake project, Cal-ITP or Shopify, whose caches do not
move, `--indirect` included; lineage-library's three marks for them go.

Moved to the eleventh, tagged `collin-engine-6`: a name in a select list that
is both a column of its `FROM` and an alias given before it was read as the
alias, where Snowflake and DuckDB read the column. Now a column a source is
known to have wins, and the alias is read through only where no source is
known to have its name. The 3507 model Snowflake project does not move, cache,
`--indirect` and dumps. Shopify moves its one edge sqlglot disputed. Cal-ITP
loses 12 parsed edges and gains 6, in 7 models, each read in the SQL and each
now the column; under `--indirect` the same 7 models lose 37 and gain 35, as
pairs that lost their value fall back to the key that still reads them.
lineage-library's two marks for it go.

Moved to the thirteenth, tagged `collin-engine-8`, past the twelfth,
`collin-engine-7`, which was never pinned. The twelfth reads a scalar subquery
in a select list: it was never analysed, so its column was drawn from the
`FROM` table with the subquery's text, and `engine.rs` read the outer side of
a correlation out of that text as the value. With it alone, two tests of 0049
failed: the engine now placed a subquery's filter, and an unaliased table in
the subquery did not shadow an outer alias of its name, so the filter went to
the outer table. The thirteenth gives an unaliased table its bare name in its
scope, and with it a column qualified with that name is read too, where it
fell to a name without its schema. `book_ratings`, `loan_titles` and
`shelf_tags` give their lineage as written. Jaffle Shop and Shopify do not
move, cache and totals, `--indirect` included; lineage-library's nineteen
marks for the two go.

Moved to `collin-engine-9`, the thirteenth with vite 6.4.6 in the fork's npm
manifests (GHSA-p4f5-76q4-ffq7). Nothing Rust changed, so the lineage cannot
move; the pin moves anyway because `cargo install --git` checks out the whole
fork at the pinned rev, and the pin decides which manifests land in the cargo
cache.
