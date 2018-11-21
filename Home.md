Problematic
===========

For a plan transfer to another PostgreSQL instance we need to:
1. Basic serialize plan operation - nodeToString()
2. Add query parameters part (used by PREPARE/EXECUTE)
3. Add relation names (for Oid specialization)
4. Instrumentation
5.Executor parameters
6. jit instrumentation
7. receiver?