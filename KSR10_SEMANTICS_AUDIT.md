# KSR-10 semantics audit

{
 "schema": "cain42.ksr10.semantics-audit.v1",
 "at": "2026-12-01T21:07:47Z",
 "study": "KSR-10",
 "question": "Are meta_search candidates priority programs scored by the domain scorer (a conflation)?",
 "method": "Scored four program shapes with cain.ksr7.engine.score: P0, add(f0,f1), f2, and a domain tree add(x,1).",
 "result": {
  "P0": "scored",
  "priority_add_f0_f1": "scored, same score as P0 on this sample",
  "priority_f2": "scored",
  "domain_tree": "KeyError: 'x'"
 },
 "finding": "CONFLATION_NOT_CONFIRMED. score() evaluates priority programs over P_OPS/P_LEAVES; a domain tree is rejected. meta_search candidates and score() are semantically consistent.",
 "consequence": "KSR-7/9 endpoints measure the quality of priority heuristics on sealed tasks, not object-level problem-solving. H05 is valid as a gate on priority-program quality but cannot support an object-level capability claim.",
 "h05_status": "UNBLOCKED, but endpoint must be labelled PRIORITY_PROGRAM_QUALITY",
 "limits": [
  "One small smoke sample; score() internals not fully re-derived here.",
  "The distinction matters for interpretation, not for whether the gate can run.",
  "No result is claimed for H05."
 ]
}
