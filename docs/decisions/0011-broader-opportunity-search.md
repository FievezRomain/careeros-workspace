# ADR 0011: Broader and personalized opportunity search

Status: proposed for Lot 2D.

Profile owns versioned search preferences and private career-direction input.
Job owns offer evidence and provider-neutral collection. Matching decides
eligibility from verified offer requirements and explicit constraints, then
orders offers using compatibility and preferences. Role hints can guide queries
and break ties between equally suitable opportunities. Every event consumer
that forwards an opportunity to Matching preserves this eligibility boundary.

An empty role-hint list keeps structured sources eligible. Public web queries
require a bounded set of usable hints. A later story derives these hints from
confirmed facts and accepted direction preferences. Source providers receive only
the terms required for retrieval.

An optional hybrid preference describes either a minimum weekly number of
remote days or a maximum monthly number of on-site days. Matching compares
source-stated quantities with compatible units. An incomparable or unavailable
schedule remains visible with an explanation. A known mismatch can exclude an
offer when the user explicitly marks the cadence required.

The AI gateway returns cited suggestions for interpreting the career direction.
Profile retains accepted preferences and confirmed facts, including relevant
achievements, responsibilities and domain knowledge. Matching keeps professional
compatibility and direction alignment interpretable on their own. A generated
role family can guide discovery without becoming a qualification claim.

The lot applies to future discovery and projections. Production rollout follows
the versioned consumer and event delivery work in V1-058.
