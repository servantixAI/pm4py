# PM4Py Feature Catalogue

This document enumerates every feature exposed by PM4Py (version `2.7.22.3`), grouped by the
top-level modules of the public API (`import pm4py`). Subpackages reachable via
`pm4py.<subpackage>` are summarised at the end.

## 1. Reading event data — `pm4py.read`
- `read_xes` — XES event log
- `read_dfg` — Directly-Follows Graph from `.dfg`
- `read_bpmn` — BPMN diagram from `.bpmn`
- `read_pnml` — Petri net from `.pnml`
- `read_ptml` — Process tree from `.ptml`
- `read_ocel` (auto-detect), `read_ocel_csv`, `read_ocel_xml`, `read_ocel_json`, `read_ocel_sqlite`
- `read_ocel2` (auto-detect), `read_ocel2_sqlite`, `read_ocel2_json`, `read_ocel2_xml`

## 2. Writing event data — `pm4py.write`
- `write_xes`, `write_dfg`, `write_bpmn`, `write_pnml`, `write_ptml`
- `write_ocel`, `write_ocel_json`, `write_ocel_csv`, `write_ocel_xml`, `write_ocel_sqlite`
- `write_ocel2`, `write_ocel2_sqlite`, `write_ocel2_xml`, `write_ocel2_json`

## 3. Process discovery — `pm4py.discovery`
- Petri-net miners: `discover_petri_net_alpha`, `discover_petri_net_alpha_plus`,
  `discover_petri_net_ilp`, `discover_petri_net_heuristics`,
  `discover_petri_net_inductive`, `discover_petri_net_genetic`
- Process-tree miner: `discover_process_tree_inductive`
- Heuristics-net miner: `discover_heuristics_net`
- BPMN miner: `discover_bpmn_inductive`
- DFG miners: `discover_dfg`, `discover_dfg_typed`, `discover_performance_dfg`,
  `discover_directly_follows_graph`, `discover_eventually_follows_graph`
- Footprints: `discover_footprints`
- Other graph/tree models: `discover_transition_system`, `discover_prefix_tree`
- Behavioural models: `discover_temporal_profile`, `discover_log_skeleton`,
  `discover_declare`, `discover_powl`
- Object-centric: `discover_otg` (object-type graph), `discover_etot` (event-type / object-type)
- Batch / correlation analysis: `discover_batches`, `correlation_miner`
- Auxiliary: `derive_minimum_self_distance`

## 4. Conformance checking — `pm4py.conformance`
- Token-based replay: `conformance_diagnostics_token_based_replay`,
  `fitness_token_based_replay`, `precision_token_based_replay`,
  `replay_prefix_tbr`, `generalization_tbr`
- Alignments: `conformance_diagnostics_alignments`, `fitness_alignments`,
  `precision_alignments`
- Footprint comparison: `conformance_diagnostics_footprints`,
  `fitness_footprints`, `precision_footprints`
- Behavioural pattern conformance: `conformance_temporal_profile`,
  `conformance_declare`, `conformance_log_skeleton`
- Object-centric: `conformance_ocdfg`, `conformance_otg`, `conformance_etot`
- Quick check: `check_is_fitting`

## 5. Filtering — `pm4py.filtering`
**Event log filters**
- `filter_log_relative_occurrence_event_attribute`
- `filter_start_activities`, `filter_end_activities`
- `filter_variants`, `filter_variants_by_coverage_percentage`, `filter_variants_top_k`
- `filter_directly_follows_relation`, `filter_eventually_follows_relation`
- `filter_time_range`, `filter_case_size`, `filter_case_performance`,
  `filter_paths_performance`
- `filter_event_attribute_values`, `filter_trace_attribute_values`
- `filter_between`, `filter_prefixes`, `filter_suffixes`, `filter_trace_segments`
- `filter_activities_rework`, `filter_four_eyes_principle`,
  `filter_activity_done_different_resources`

**DFG filters**
- `filter_dfg_activities_percentage`, `filter_dfg_paths_percentage`

**OCEL filters**
- `filter_ocel_event_attribute`, `filter_ocel_object_attribute`
- `filter_ocel_object_types_allowed_activities`, `filter_ocel_object_per_type_count`
- `filter_ocel_start_events_per_object_type`, `filter_ocel_end_events_per_object_type`
- `filter_ocel_events_timestamp`, `filter_ocel_events`, `filter_ocel_objects`
- `filter_ocel_object_types`, `filter_ocel_activities_connected_object_type`
- Connected-component filters: `filter_ocel_cc_object`, `filter_ocel_cc_length`,
  `filter_ocel_cc_otype`, `filter_ocel_cc_activity`

## 6. Object-Centric Event Logs — `pm4py.ocel`
- Summaries: `ocel_objects_interactions_summary`, `ocel_temporal_summary`,
  `ocel_objects_summary`, `ocel_object_type_activities`, `ocel_objects_ot_count`
- Metadata: `ocel_get_object_types`, `ocel_get_attribute_names`
- Transformations: `ocel_flattening`, `ocel_drop_duplicates`, `ocel_merge_duplicates`,
  `ocel_sort_by_additional_column`, `ocel_add_index_based_timedelta`
- Sampling / clustering: `sample_ocel_objects`, `sample_ocel_connected_components`,
  `cluster_equivalent_ocel`
- Discovery: `discover_ocdfg`, `discover_oc_petri_net`, `discover_objects_graph`
- Enrichment: `ocel_o2o_enrichment`, `ocel_e2o_lifecycle_enrichment`

## 7. Visualization — `pm4py.vis`
For each model type, both an interactive `view_*` and a `save_vis_*` function:
- Petri net (`view_petri_net` / `save_vis_petri_net`)
- DFG (`view_dfg`, `view_performance_dfg`)
- Process tree (`view_process_tree`)
- BPMN (`view_bpmn`)
- Heuristics net (`view_heuristics_net`)
- OCDFG (`view_ocdfg`), OC Petri net (`view_ocpn`)
- Social-network analysis (`view_sna`)
- Dotted chart (`view_dotted_chart`)
- Performance spectrum (`view_performance_spectrum`)
- Case duration graph (`view_case_duration_graph`)
- Events-per-time graph (`view_events_per_time_graph`)
- Events distribution graph (`view_events_distribution_graph`)
- Network analysis (`view_network_analysis`)
- Transition system (`view_transition_system`)
- Prefix tree (`view_prefix_tree`)
- Object graph (`view_object_graph`)
- Alignments (`view_alignments`)
- Footprints (`view_footprints`)
- POWL (`view_powl`)

## 8. Conversion — `pm4py.convert`
- Log shape conversions: `convert_to_event_log`, `convert_to_event_stream`,
  `convert_to_dataframe`, `convert_log_to_time_intervals`
- Model conversions: `convert_to_bpmn`, `convert_to_petri_net`,
  `convert_to_process_tree`, `convert_to_reachability_graph`, `convert_to_powl`
- Petri-net variants: `convert_petri_net_type`, `convert_petri_net_to_networkx`
- Object-centric: `convert_log_to_ocel`, `convert_ocel_to_networkx`
- Graph form: `convert_log_to_networkx`

## 9. Analysis — `pm4py.analysis`
- Net analysis: `check_soundness`, `check_is_workflow_net`, `simplicity_petri_net`,
  `maximal_decomposition`, `reduce_petri_net_invisibles`,
  `reduce_petri_net_implicit_places`, `generate_marking`, `get_enabled_transitions`,
  `solve_marking_equation`, `solve_extended_marking_equation`,
  `construct_synchronous_product_net`
- Log preparation: `cluster_log`, `insert_artificial_start_end`,
  `insert_case_arrival_finish_rate`, `insert_case_service_waiting_time`
- Distance / similarity: `compute_emd`, `behavioral_similarity`,
  `structural_similarity`, `embeddings_similarity`, `label_sets_similarity`
- Label utilities: `get_activity_labels`, `replace_activity_labels`,
  `map_labels_from_second_model`

## 10. Statistics — `pm4py.stats`
- Activities: `get_start_activities`, `get_end_activities`,
  `get_activity_position_summary`, `get_rework_cases_per_activity`
- Attributes: `get_event_attributes`, `get_event_attribute_values`,
  `get_trace_attributes`, `get_trace_attribute_values`
- Variants: `get_variants`, `get_variants_as_tuples`,
  `get_variants_paths_duration`, `split_by_process_variant`,
  `get_frequent_trace_segments`, `get_stochastic_language`
- Time / performance: `get_case_arrival_average`, `get_case_overlap`,
  `get_cycle_time`, `get_all_case_durations`, `get_case_duration`,
  `get_service_time`
- Self-distance: `get_minimum_self_distances`, `get_minimum_self_distance_witnesses`
- Multidimensional analysis: `get_process_cube`

## 11. Simulation — `pm4py.sim`
- `play_out` — token-based playout for Petri nets / process trees / DFGs
- `generate_process_tree` — synthetic process-tree generator (PTandLogGenerator)

## 12. Machine Learning — `pm4py.ml`
- `split_train_test`, `get_prefixes_from_log`
- Feature extraction: `extract_features_dataframe`, `extract_temporal_features_dataframe`,
  `extract_outcome_enriched_dataframe`, `extract_target_vector`,
  `extract_ocel_features`

## 13. Organisational mining — `pm4py.org`
- Resource networks: `discover_handover_of_work_network`,
  `discover_subcontracting_network`, `discover_working_together_network`
- Resource similarity: `discover_activity_based_resource_similarity`
- Roles: `discover_organizational_roles`
- Network analysis: `discover_network_analysis`

## 14. Higher-order functions — `pm4py.hof`
- `filter_log`, `filter_trace`, `sort_log`, `sort_trace`

## 15. LLM integration — `pm4py.llm`
- LLM clients: `openai_query`, `google_query`, `anthropic_query`
- Textual abstractions for prompting: `abstract_dfg`, `abstract_variants`,
  `abstract_event_stream`, `abstract_petri_net`, `abstract_log_attributes`,
  `abstract_log_features`, `abstract_temporal_profile`, `abstract_case`,
  `abstract_declare`, `abstract_log_skeleton`,
  `abstract_ocel`, `abstract_ocel_ocdfg`, `abstract_ocel_features`
- High-level helpers: `clustering`, `nlp_to_log_query`, `nlp_to_log_filter`,
  `automated_hypotheses_formulation`, `explain_visualization`

## 16. Privacy / anonymisation — `pm4py.privacy`
- `anonymize_differential_privacy` — differential-privacy anonymisation (PRIPEL).

## 17. External connectors — `pm4py.connectors`
Tabular event logs:
- `extract_log_outlook_mails`, `extract_log_outlook_calendar`
- `extract_log_windows_events`
- `extract_log_chrome_history`, `extract_log_firefox_history`
- `extract_log_github`, `extract_log_camunda_workflow`
- `extract_log_sap_o2c`, `extract_log_sap_accounting`

OCEL versions of all the above:
- `extract_ocel_outlook_mails`, `extract_ocel_outlook_calendar`,
  `extract_ocel_windows_events`, `extract_ocel_chrome_history`,
  `extract_ocel_firefox_history`, `extract_ocel_github`,
  `extract_ocel_camunda_workflow`, `extract_ocel_sap_o2c`,
  `extract_ocel_sap_accounting`

## 18. Utilities — `pm4py.utils`
- `format_dataframe`, `parse_event_log_string`, `parse_process_tree`,
  `parse_powl_model_string`
- `serialize`, `deserialize`
- `set_classifier`, `rebase`
- `project_on_event_attribute`, `sample_cases`, `sample_events`

## 19. Command-line interface — `pm4py.cli`
- `cli_interface()` exposes CLI entry points for reading logs, applying SNA, and
  saving outputs (invoked through the `pm4py` console script in `setup.py`).

## 20. Core domain objects — `pm4py.objects`
Top-level re-exports: `PetriNet`, `Marking`, `ProcessTree`, `OCEL`, `BPMN`.
Subpackages cover: `bpmn`, `dfg`, `heuristics_net`, `log` (EventLog/EventStream/Trace),
`petri_net` (incl. data, stochastic, performance), `process_tree`, `powl`,
`transition_system`, `trie`, `ocel`, `ocpn`, `oc_causal_net`, `org`,
`random_variables`, `stochastic_petri`, `genetic_matrix`, plus a `conversion`
sub-tree implementing in-process model translations.

## 21. Algorithm subpackages — `pm4py.algo`
- `discovery` — alpha, alpha+, ILP, heuristics, inductive, genetic, DFG, footprints,
  declare, log skeleton, temporal profile, transition system, performance spectrum,
  prefix tree, batches, minimum self-distance, correlation mining, POWL, OCEL miners
- `conformance` — alignments, anti-alignments, multi-alignments, token-replay,
  footprints, declare, log skeleton, temporal profile, OCEL conformance
- `evaluation` — replay fitness, precision, generalization, simplicity,
  earth-mover distance
- `analysis`, `filtering`, `merging`, `reduction`, `transformation`
- `clustering` (profile- and trace-attribute-driven)
- `concept_drift`
- `decision_mining`
- `organizational_mining` — SNA, roles, resource profiles, local diagnostics,
  network analysis
- `simulation` — playout, Monte Carlo simulation, tree generator
- `querying` — LLM-backed querying
- `anonymization` — PRIPEL, trace-variant query
- `connectors` — backing implementations for `pm4py.connectors`
- `label_splitting`

## 22. Statistics subpackages — `pm4py.statistics`
Per-domain statistics modules: `attributes`, `start_activities`, `end_activities`,
`variants`, `traces`, `eventually_follows`, `concurrent_activities`,
`chaotic_activities`, `passed_time`, `service_time`, `sojourn_time`, `rework`,
`overlap`, `process_cube`, plus dedicated `ocel` statistics.

## 23. Visualization subpackages — `pm4py.visualization`
Renderers for: `petri_net`, `process_tree`, `bpmn`, `dfg`, `heuristics_net`,
`powl`, `transition_system`, `trie`, `ocel`, `sna`, `dotted_chart`, `footprints`,
`graphs`, `network_analysis`, `align_table`, `decisiontree`,
`performance_spectrum`, `variants_duration`, `networkx`, plus shared `common` utils.

## 24. Streaming — `pm4py.streaming`
Streaming counterparts for incremental process mining:
- `stream` (event-stream abstraction)
- `importer`, `conversion`, `connectors`, `util`
- `algo` — streaming discovery (DFG/heuristics), conformance (TBR/footprints),
  and other online operators

## 25. Utility helpers — `pm4py.util`
- Time/date: `business_hours`, `dt_parsing`, `intervaltree`
- Data: `pandas_utils`, `compression`, `nx_utils`, `points_subset`,
  `ml_utils`, `rustxes_utils`
- LP and combinatorics: `lp`, `prefixspan`, `regex`, `string_distance`,
  `labels_similarity`
- Visualisation: `colors`, `vis_utils`
- Misc: `constants`, `xes_constants`, `variants_util`, `exec_utils`,
  `hie_utils`, `thread_utils`, `deprecation`, `typing`
