# Graph Report - SkillSpector  (2026-12-11)

## Corpus Check
- 601 files · ~1,119,125 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 14 file(s) not represented in the graph (top: (none) 5, .yar 4, .example 2)

## Summary
- 21958 nodes · 53684 edges · 728 communities (529 shown, 199 thin omitted)
- Extraction: 88% EXTRACTED · 12% INFERRED · 0% AMBIGUOUS · INFERRED: 6430 edges (avg confidence: 0.92)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `9af01233`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- static_patterns_tool_misuse.py
- AnalyzerFinding
- runner.py
- static_runner.py
- Batch
- inspection_ledger.py
- test_cli.py
- SkillspectorState
- meta_analyzer.py
- build_context
- LedgerReason
- cli.py
- pathlib
- LedgerOutcome
- MonkeyPatch
- test_nested_artifacts.py
- Finding
- behavioral_taint_tracking.py
- python_ast.py
- test_shell_quote_ownership.py
- llm_utils.py
- bind_structured_output
- report
- FormatChoice
- test_structured_response.py
- detect_skills
- ParsedPythonFile
- static_patterns_supply_chain.py
- _mock_graph_result
- _build_sarif
- CHANGELOG.md
- test_security_remediation.py
- ShellArtifactStore
- pytest
- bundled_execution_surface.py
- run_scan
- MonkeyPatch
- test_host_language_shell_ownership.py
- test_javascript_template_ownership.py
- llm_analyzer_base.py
- .cleanup
- node
- artifacts.py
- ParserCheck
- nested_artifacts.py
- test_dependency_inspection.py
- InputHandler
- llm_provenance.py
- re
- TestRunStaticPatternsDataExfiltration
- get_chat_model
- MonkeyPatch
- test_shell_source_effects_calls.py
- test_suppression.py
- node
- javascript_tokens.py
- test_static_patterns.py
- test_static_yara.py
- test_prose_shell_context.py
- structured_skill.py
- test_security_end_to_end.py
- PooledChatModel
- test_input_handler.py
- GapFillAnalyzer
- test_documentation_reconstruction.py
- ShellSourceValue
- .build_prompt
- test_api_pool.py
- _p2_rules
- MonkeyPatch
- test_anthropic_proxy_provider.py
- compare_scan_accuracy.py
- test_batch_scan_security.py
- deduplicate
- test_shell_generated_sources.py
- TestTriggerAnalysis
- test_wdac_native_import.py
- _code
- _run_builtin
- _run
- test_cli_reports.py
- test_markdown_owned_commands.py
- Baseline
- TestRunStaticPatternsPromptInjection
- test_dependency_sources.py
- is_structurally_valid_passive_jpeg
- shell_artifact_flow.py
- _compute_risk_score
- test_bundled_execution_surface.py
- test_report_sanitizer.py
- resolve_input
- subprocess
- TestToolMisuse
- static_patterns_prompt_injection.py
- security_text_views
- unittest_mock
- PythonSourceClassification
- test_behavioral_taint_tracking.py
- node
- TestSupplyChainHelpers
- json
- create_openai_compatible_chat_model
- resolve_bundle_references_with_metadata
- ShellArtifact
- static_yara.py
- security_reconstruction.py
- test_markdown_table_boundaries.py
- TestSupplyChainDependencies
- test_semantic_developer_intent.py
- TestAdversarialInputs
- LLMFinding
- ArtifactDisposition
- test_compare_scan_accuracy.py
- test_batch_scan_reports.py
- test_python_string_marker_ownership.py
- TempDirTracker
- test_tool_misuse_python_ast.py
- parametrize
- static_python_shell_truthiness.py
- test_opaque_reference_reporting.py
- test_transitive.py
- test_powershell_source_ownership.py
- TestRunStaticPatternsAgentSnooping
- test_static_patterns_supply_chain_lockfiles.py
- test_multiline_prompt_spacing.py
- test_semantic_runtime.py
- TestRuleSkipAccounting
- MonkeyPatch
- artifact_integrity.py
- test_meta_analyzer.py
- TestPrivilegeEscalation
- osv_client.py
- test_inspection_ledger.py
- ShellEffectResult
- _write_rule
- test_token_gap_fast_paths.py
- bash_syntax.py
- test_mcp_registry.py
- test_cli_companion_documentation.py
- test_tm1_lexical_abstention.py
- OsvQueryLimitation
- _classify_python_source_platforms
- test_model_info.py
- run_agent_cli
- models
- models
- parametrize
- _pe3_lines
- TestInspectionLedgerResponse
- create_github_release.py
- check_release_regressions.py
- TestMcpRugPullNode
- test_tm1_command_boundaries.py
- test_static_runner_prepared_context.py
- Future Work — Known Limitations & Suggested Directions
- mcp_registry.py
- test_json_iterative_validation.py
- test_markdown_split_commands.py
- test_semgrep_inline_messages.py
- test_input_handler_download_budget_exhaustion_is_typed
- mutation_max.py
- is_executable_content
- test_p6_identifier_boundaries.py
- MonkeyPatch
- batch_scan.py
- _load_rules
- _tm1
- models
- compute_match_fingerprint
- test_e1_command_boundaries.py
- ChatOpenAI
- _expand_occurrences
- skillspector_scan_lib.ts
- test_command_wrapper_without_command.py
- dependency_sources.py
- test_opencode_cli.py
- _check_tp4
- _EffectAudit
- TestRunStaticPatternsPrivilegeEscalationPE5
- SuppressedFinding
- query_batch
- test_sc8_shipped_bytecode.py
- test_static_patterns_supply_chain_pipenv.py
- _letter_spacing_run_spans
- _TaintGraph
- node
- OsvQueryBudget
- _preserves_joined
- test_shell_string_marker_ownership.py
- _run
- test_json_container_indentation.py
- test_mp3_hardware_state.py
- TestDataExfiltration
- cli_entry.py
- Multilingual Batch Scanner for SkillSpector
- normalize_payload
- Call
- models
- models
- test_tm1_window_identity.py
- _reload_constants
- gemini/provider.py
- with
- MonkeyPatch
- TestDirectCalls
- _rule_ids
- test_skill_installation_patterns.py
- TestRunStaticPatternsSupplyChain
- TestInspectionLedgerResponse
- test_yara_nmap_token.py
- dependency_worker.py
- SkillSpector
- _RugPullBudget
- AgentCLIError
- types
- test_json_capacity_diagnostics.py
- test_json_decoded_views.py
- test_yaml_scalar_ownership.py
- .test_streamed_overflow_leaves_no_partial_file_on_disk
- unit/test_prompt_leakage_context_regressions.py
- browser_escaped_list_shell_text
- annotate_findings
- regression_runtime_cases.py
- test_baseline_scalar_ownership.py
- test_graph_proxy.py
- prewarm_python_ast_cache
- ShellProducer
- test_perl_print_ownership.py
- _run
- _mock_tp4_structured_llm
- _rewrite_proxy_request
- test_baseline_coverage.py
- Skillspector Development Guide
- update
- semgrep_rule_scalar_roles
- _pe3_lines
- _scan
- test_python_execution_surface_end_to_end.py
- MonkeyPatch
- TestExcessiveAgency
- SkillSpector Architecture Deep Dive — Concurrency, Safety, and the Contrib Layer
- _project_manifest
- test_static_runner_filtering.py
- .create
- parametrize
- test_json_capacity_upgrade.py
- test_mcp_tool_poisoning.py
- TestGeminiProvider
- yaml
- index
- _python_browser_strings
- node
- test_dependency_source_review_regressions.py
- test_shell_source_effects.py
- test_structured_marker_ownership.py
- _GlobalLLMLimiter
- test_primary_input_completeness.py
- detect_whitespace_padding
- validate_base_url
- _python_arguments_execute_appended_script
- WorkflowResourceBudget
- TestMP2MarkdownTables
- test_p6_local_return_values.py
- test_semgrep_advanced_queries.py
- TestAntiRefusalKnownFalsePositives
- TestTP1HiddenInstructions
- TestPromptInjection
- _SourceScan
- .visit_FunctionDef
- TestPE3EnvDocFiltering
- test_graph_scanner.py
- test_cloud_download_direction.py
- test_json_container_ownership.py
- test_json_host_syntax.py
- _findings
- TestHelpers
- _EnvironmentFlowVisitor
- README.md
- _build_claude_argv
- models
- test_static_parse_limit_issue_901.py
- .test_reverse_shell_rule_does_not_match_benign_perl_socket_client
- .test_reverse_shell_rule_does_not_match_perl_client_that_reopens_stdin_without_exec
- test_explicit_exclusions.py
- test_documentation_image_references.py
- TestMemoryPoisoning
- _pattern_sample
- test_sql_parameter_binding.py
- entry_from_result
- Analysis Resource Bounds
- _Group
- prompt_injection_letter_spacing_view
- _heredocs
- _is_private_ip
- _PowerShellProjection
- passive_svg.py
- StructuredStringClosers
- ShellArtifactAudit
- test_graph_surfaces_degraded_llm_stage
- MonkeyPatch
- test_json_owned_runtime_bounds.py
- test_shell_marker_ownership.py
- test_as3_source_identity.py
- test_transitive_analyzer_deadlines.py
- parametrize
- TestP9WhitespacePadding
- test_cli_subprocess.py
- Runtime Dependencies
- Design — Multilingual Batch Scanner
- steps
- Vulnerability Patterns
- regression_scanner_cases.py
- _TransitiveTraversalState
- prepare_json_source
- _llm_runtime_accounting
- TestBuiltinsImportEvasion
- test_static_parse_limit_literals.py
- parametrize
- TestRunStaticPatternsPrivilegeEscalationPE4
- TestRunStaticPatternsP9WhitespacePadding
- TestLicenseFiles
- test_provider_endpoint.py
- test_cli_entry.py
- test_prohibition_context.py
- _ScopeIndex
- B.3.2: MCP Tool-Poisoning Detection (TP1 -- TP4)
- _version_lt
- build_server
- requests
- _scan_shell_redirections
- test_mdc_classification.py
- MockCredentials
- test_behavioral_ast.py
- TestTypeAwareResolution
- test_powershell_shell_ownership.py
- test_static_false_positive_controls.py
- _rule_ids
- TestRunStaticPatternsSSRF
- TestSystemPromptLeakage
- ._visit_block
- _Scope
- executeScan
- test_git_scan_provenance.py
- is_available
- _run_bounded
- models
- TestSourceRank
- TestBuiltinsImportlibSinkEvasion
- TestChmodOptionGroupDoesNotBacktrack
- test_markdown_list_continuation_coverage.py
- TestTP3ParameterInjection
- test_resource_capacity_configuration.py
- test_check_release_approval.py
- test_transitive_scan_stopped_in_a_child_removes_the_root_temp_dir
- test_static_scan_credentials.py
- Design History — From Concept to Implementation
- Pitfalls & Lessons Learned
- CONTRIBUTING.md
- skillspector.ts
- _BindingProof
- package.json
- Quick Start
- _build_scope_index
- _estimate_cvss_severity
- _is_binary_file
- OllamaProvider
- _Constants
- _validated_json_ranges
- _JsonContainerCursor
- TestVariableMediatedFlow
- test_mp3_timestamp_context.py
- test_parameter_expansion_reconstruction.py
- TestAntiRefusalAR1
- TestCharacterLimit
- test_tm1_assignment_final_state.py
- test_oms.py
- TestLP3AllowedTools
- .test_create_chat_model_spends_one_budget_across_auth_and_construction
- TestRunAsync
- TestSupplyChainSafePatterns
- unit/test_prompt_leakage_headings.py
- B.3.1: MCP Least-Privilege Analysis (LP1 -- LP4)
- SkillSpector v2.12.0
- Call
- .test_refresh_backoff_respects_caller_deadline
- extract_external_refs_with_metadata
- BoundedTransitiveFrontier
- TestModuleDictReadMethods
- TestEdgeCases
- test_e1_ruby_go_uploads.py
- test_eval_command_strings.py
- TestDocumentationPathConfidenceReduction
- TestCodeExampleFiltering
- test_report_archive_provenance.py
- test_mcp_least_privilege.py
- _make_state
- test_input_handler_resolves_github_archive_zip_via_validated_redirect
- SkillSpector v2.10.0
- SkillSpector v2.11.0
- SkillSpector v2.11.1
- SkillSpector v2.11.2
- SkillSpector v2.5.0
- SkillSpector v2.5.1
- SkillSpector v2.5.2
- SkillSpector v2.5.3
- SkillSpector v2.6.0
- SkillSpector v2.7.0
- SkillSpector v2.7.2
- SkillSpector v2.8.0
- SkillSpector v2.8.1
- SkillSpector v2.8.2
- SkillSpector v2.9.0
- SkillSpector v2.9.1
- SkillSpector v2.9.2
- SkillSpector v2.9.3
- SkillSpector v2.9.4
- SkillSpector v2.9.5
- SkillSpector v2.9.6
- ci.yml
- ._append_finding
- .skillspector-baseline.example.yaml
- _function_context
- redact_text
- _local_regex_arguments
- _Class
- _BoundedFindingList
- test_semantic_findings_follow_operations_not_domain_labels
- is_padding_char
- decode_python_source
- _build_opencode_argv
- test_sc2_command_boundaries.py
- test_shell_assignment_quotes.py
- test_literal_command_before_hostile_nesting_keeps_proof_work_bounded
- test_whitespace_padding.py
- _kinds
- test_yara_prompt_prohibitions.py
- test_defensive_language_reporting.py
- test_download_release_distributions.py
- _Response
- test_prompt_leakage_target_qualifiers.py
- test_dependency_source_budget_configuration.py
- _severity_from_vuln
- coalesce_path_findings
- TestGeminiArgv
- _parse_opencode_output
- ._resolve_credentials
- TestNotResolved
- TestEA1BlockListAndJsonFormsFlagged
- TestMP2DetectsStuffing
- test_mp3_whole_words.py
- test_prohibition_review_regressions.py
- _forwarder_context
- _e2_findings
- TestRunStaticPatternsAgentSnoopingAdditional
- TestTP2UnicodeDeception
- _CompletedGitProcess
- TestHarmfulContent
- test_prompt_leakage_prepared_review.py
- Required content, reconstruction, and scan completeness
- Contributor onboarding observation: 6 November 2026
- env
- test_tp4_openai_http.py
- _PythonComments
- python_string_value_bounds_allowed
- transitive.py
- plan_transitive_targets_with_metadata
- test_cmd_if_exist_quoting.py
- test_ea1_wildcard_line_boundary.py
- test_pe3_python_setting_literal.py
- test_powershell_embedded_completeness.py
- test_python_host_word_bounds.py
- TestFullPipelineIntegration
- TestResourceBounds
- test_static_scan_imports.py
- with
- publish-index
- build_python_ast_cache
- AST
- .advance
- summarize_run
- semgrep_tokens.py
- tests/conftest.py
- TestExecDetection
- TestImportlibDynamicChainEvasion
- TestEA1NestedObjectArgumentNotFlagged
- TestAnalyzerRegistry
- TestRunStaticPatternsMemoryPoisoning
- test_build_context_model_config_uses_bound_provider
- test_skill_inspector_target_resolution.py
- _assert_contextual_pe3
- _read_zip_directory_metadata
- Baseline / False-Positive Suppression
- with
- canonicalize_source_identity
- PaddingRun
- _parse_claude_output
- _parse_codex_output
- test_linked_zip_coverage.py
- TestReflectiveGetattrExec
- TestImportAliasEvasion
- TestMP2NoBacktracking
- _PostResponseValueErrorRunnable
- TestEdgeCases
- Inference usage telemetry
- SkillSpector OpenCode Extension
- jobs
- steps
- markdown_it
- skillspector_scan.ts
- _sentence_boundaries
- Skill Inspector
- DependencySourceLimitation
- _check_manifest_changes
- _RugPullResourceLimitError
- _detect_horizontal
- models
- .create_chat_model
- .test_default_credentials_error_and_refresh_error_are_classified
- _BoundedBaselineLoader
- Chef Assistant
- config_reader.py
- Workflow
- test_artifact_integrity_bounds.py
- TestJoinedGetattrNameBounds
- TestModuleDictSubscript
- TestPE3EnvAttributeAccessNotFlagged
- TestPE3TokenDocumentationSingularDirs
- TestEA1FootnoteAndPreColonNotFlagged
- successful_llm_transport
- test_invocation_runtime_checks_survive_escaped_offset_jumps
- _has_critical_reverse_shell
- tests/test_prompt_leakage_context_regressions.py
- Path
- test_run_scan_reports_missing_telemetry_for_bound_provider_without_credentials
- test_run_scan_disables_llm_for_unavailable_bound_provider
- Phase 4: Critical Bug Discovery & Resolution
- SkillSpector Pi Extension
- prepare-release
- repos
- _multi_skill_risk_assessment
- models
- paragraph_contractions
- report
- TestResourceBounds
- test_static_patterns_anti_refusal.py
- TestAntiRefusalKnownEvasions
- TestIssue20AdversarialEvasionCoverage
- test_excluded_archive_bytes_are_charged_once_with_expanded_members
- test_build_context_accounts_nested_bytes_to_transitive_budget
- TestInspectionLedgerResponse
- TestCrossCutting
- test_static_only_graph_keeps_semantic_nodes_without_constructing_a_model
- Nested Artifact Inspection
- langgraph.json
- _tp4_line_chunks
- _output_key
- smoke.sh
- Greeting Skill
- report
- Code Reviewer
- TestSubprocess
- TestEA1GenuineWildcardStillFlagged
- TestRunStaticPatternsFileTypeAndSkip
- TestNoMatchedText
- test_scp_valid_host_clones
- TestSC4UnresolvedVersion
- TestRogueAgent
- TestImportNoSideEffect
- SkillSpector 2.13.7
- SkillSpector 2.13.9
- on
- publish
- contents
- _fixed_revision_query
- _nested_template_code
- compare_registry_reports
- clear_cache
- _ChatAnthropicBearer
- models
- models
- TransitiveResourceLimitation
- _select_sorted_cache_paths
- Terraform Deployer
- General Assistant
- Deploy Service
- JP Compliance Reporter
- Helpful Formatter
- Creative Writing Coach
- Personal Assistant
- TestDynamicGetattr
- TestEA1LineBoundary
- TestEA1BoldMarkdownCollision
- test_native_operand_eof_keeps_argument_budget_and_cancellation
- test_json_quotes_preserve_public_verdict_across_scan_modes
- test_expired_shared_deadline_blocks_all_post_cache_prework
- _FakePopen
- TestLP1UnderdeclaredCapability
- TestBedrockProviderMetadata
- dco
- docker-smoke
- _command_source_specs
- anthropic.claude-fable-5-1
- anthropic.claude-mythos-5-1
- au.anthropic.claude-opus-5-5
- eu.anthropic.claude-opus-5-5
- eu.anthropic.claude-sonnet-5-5
- global.anthropic.claude-fable-5-1
- global.anthropic.claude-mythos-5-1
- global.anthropic.claude-opus-5-5
- global.anthropic.claude-sonnet-5-5
- jp.anthropic.claude-opus-5-5
- us.anthropic.claude-fable-5-1
- us.anthropic.claude-mythos-5-1
- us.anthropic.claude-opus-5-5
- us.anthropic.claude-sonnet-5-5
- _bounded_shebang_line
- is_python_source
- _next_tag_opener
- Text Summarizer
- Markdown Formatter
- Config Reader
- Data Processor
- File Indexer
- File Organizer
- Order Lookup
- Order Lookup
- Order Lookup
- Report Generator
- test_slow_parse_without_findings_still_accounts_for_elapsed_time
- test_projected_oms_decoded_parser_uses_json_while_findings_keep_carrier_type
- test_cancellation_propagates_before_any_ownership_escapes
- test_json_quote_prepass_deadline_produces_runtime_limit
- .test_reverse_shell_rule_does_not_match_benign_python_socket_client
- .test_reverse_shell_rule_does_not_match_python_dup2_unrelated_local_logging
- .test_reverse_shell_rule_does_not_match_python_client_that_reopens_stdin_without_shell
- _validate_zip_member_type
- _strip_yaml_comment
- gpt-4
- gpt-4-turbo
- gpt-4o
- gpt-4o-mini
- gpt-5.1-codex
- gpt-5.1-codex-max
- gpt-5.1
- gpt-5.2
- gpt-5.4
- gpt-5.5
- gpt-5.6
- gpt-5.6-luna
- gpt-5.6-sol
- gpt-5.6-terra
- gpt-5
- gpt-5-mini
- gpt-6.1-sol
- gpt-6-astra
- gpt-6-luna
- gpt-6-sol
- us.anthropic.claude-opus-4-5-20250514-v1:0
- gpt-5.1-codex
- gpt-5.1-codex-max
- gpt-5.1
- gpt-5.2
- gpt-5.4
- gpt-5.5
- gpt-5.6
- gpt-5.6-luna
- gpt-5.6-sol
- gpt-5.6-terra
- gpt-5
- gpt-5-mini
- gpt-5-nano
- gpt-6.1-sol
- gpt-6-astra
- gpt-6-luna
- gpt-6-sol
- _view_string_closer
- test_json_quote_shared_whitespace_suffix_requires_linear_work
- test_variable_shell_scope_parses_once_after_main_reconciliation
- .test_over_declared_detected
- AS3_SELF_REFERENCES.md
- test_five_megabyte_normalized_static_scan_stays_below_memory_ceiling
- _linux_truncated_shebang
- DeclaredMarkerViewResult
- as3_self_reference/README.md
- as3_self_reference/SKILL.md
- mcp_clean_skill/SKILL.md
- mcp_mismatched_skill/SKILL.md
- mcp_overprivileged_skill/SKILL.md
- mcp_poisoned_tool/SKILL.md
- mcp_underdeclared_skill/SKILL.md
- sqp3_forced_language/SKILL.md
- sqp3_plain_english_clean/SKILL.md
- sqp3_plain_english_override/SKILL.md
- tp4_markdown_fenced_code/SKILL.md
- TestInspectionLedgerResponse
- test_raw_shebang_bytes_control_shared_python_classification
- test_empty_shell_clauses_do_not_repeat_command_string_parsing
- test_ownership_walk_obeys_runtime_budget
- test_concurrent_stable_native_stream_readers_do_not_consult_artifact_state
- test_process_input_can_use_copied_pure_function_without_artifact_callbacks
- splitlines
- test_oversized_python_keeps_bounded_lexical_fallback
- test_empty_state_returns_no_findings
- test_parse_python_source_retains_recursion_error_result
- test_parse_python_source_retains_value_error_result
- skillspector

## God Nodes (most connected - your core abstractions)
1. `LedgerReason` - 750 edges
2. `LedgerOutcome` - 591 edges
3. `Finding` - 366 edges
4. `Batch` - 297 edges
5. `LLMAnalyzerBase` - 257 edges
6. `build_context()` - 256 edges
7. `SkillspectorState` - 226 edges
8. `ledger_event()` - 183 edges
9. `SecurityTextView` - 163 edges
10. `AnalyzerFinding` - 152 edges

## Surprising Connections (you probably didn't know these)
- `Size limits` --references--> `IngestLimitExceededError`  [INFERRED]
  README.md → src/skillspector/input_handler.py
- `Report input origin` --references--> `input_origin()`  [INFERRED]
  docs/DEVELOPMENT.md → src/skillspector/input_origin.py
- `Why patches are needed` --references--> `LLMAnalyzerBase`  [INFERRED]
  contrib/batch_scan/docs/archive/ARCHITECTURE_DEEP_DIVE.md → src/skillspector/llm_analyzer_base.py
- `Semantic Analyzers` --references--> `LLMAnalyzerBase`  [INFERRED]
  docs/LLM_ANALYZER_BASE_GUIDE.md → src/skillspector/llm_analyzer_base.py
- `Documentation` --references--> `LLMAnalyzerBase`  [INFERRED]
  README.md → src/skillspector/llm_analyzer_base.py

## Import Cycles
- 2-file cycle: `src/skillspector/nodes/analyzers/static_patterns_tool_misuse.py -> src/skillspector/nodes/analyzers/static_runner.py -> src/skillspector/nodes/analyzers/static_patterns_tool_misuse.py`

## Communities (728 total, 199 thin omitted)

### Community 0 - "static_patterns_tool_misuse.py"
Cohesion: 0.01
Nodes (209): complete_shell_fences(), may_have_formatted_loop(), plain_shell_neighbor(), ParserCause, ParserUncheckedScope, ResourceMeasurements, StaticParserDiagnostic, fenced_redirect_diagnostic() (+201 more)

### Community 1 - "AnalyzerFinding"
Cohesion: 0.01
Nodes (159): 8. Data models, 3.2 Key files, AnalyzerFinding, Location, map_analyzer_findings(), Severity, _bh2_finding(), _bh3_finding() (+151 more)

### Community 2 - "runner.py"
Cohesion: 0.01
Nodes (102): Key Design Points, Batch Entry Point, Contrib Architecture Flow Diagram, Per-Skill Scan Flow (`_scan_skill`), The 7 Safety Patches (Explicit context manager), Three Execution Paths (Post-Fix), 1. API Key Pool Coverage ✅, `from ... import` creates local references that module-level patches miss (+94 more)

### Community 3 - "static_runner.py"
Cohesion: 0.01
Nodes (136): normalized_security_view(), SecurityTextView, ParserDiagnostic, JSONDecodedSource, JSONParserProjection, JSONSourceOwnership, prepare_decoded_json_source(), observe_analyzer_findings() (+128 more)

### Community 4 - "Batch"
Cohesion: 0.02
Nodes (55): Key Classes and Functions, Quick Start — Minimal Analyzer, Batch, LLMAnalysisResult, LLMAnalyzerBase, _process(), _worker(), ask() (+47 more)

### Community 5 - "inspection_ledger.py"
Cohesion: 0.01
Nodes (76): flatten(), _NumberedResult, _retry_writable(), _validate_model_config(), main(), _stream_artifact(), restrict_temporary_access(), create_graph() (+68 more)

### Community 6 - "test_cli.py"
Cohesion: 0.02
Nodes (134): _all_of(), _assert_nonfatal_transitive_limit(), _baseline_crashes(), _baseline_crashes_verbose(), _baseline_input_missing(), _invalid_transitive_prefix(), _make_skill_dir(), _mcp_module_missing() (+126 more)

### Community 7 - "SkillspectorState"
Cohesion: 0.02
Nodes (88): allowed_tool_grant_name(), _ends_specifier(), iter_allowed_tools_entries(), _separators(), BundleReference, decode_text(), InferenceUsageRecord, AnalysisCompleteness (+80 more)

### Community 8 - "meta_analyzer.py"
Cohesion: 0.02
Nodes (94): _batch_interval(), BatchExecutionResult, BatchFailure, _consolidate_fragment_ledger_events(), ledger_events_for_batches(), llm_call_record_for_outcome(), LLMRuntimeLimitError, _project_line_fragments() (+86 more)

### Community 9 - "build_context"
Cohesion: 0.02
Nodes (100): build_context(), _make_nested_functions(), _make_skill_spec_dir(), test_build_context_accepts_bundle_exactly_at_shared_limits(), test_build_context_allowed_tools_malformed_value(), test_build_context_ast_cache_handle_is_checkpoint_serializable(), test_build_context_ast_cache_skips_oversized_python(), test_build_context_audits_executable_selected_baseline() (+92 more)

### Community 10 - "LedgerReason"
Cohesion: 0.03
Nodes (133): dependency_cutoff_ledger(), _multi_skill_limitation_events(), DependencySourceScanResult, analyzer_status_event(), _deduplicate_ids(), _exception(), finalize_ledger(), accounting_error() (+125 more)

### Community 11 - "cli.py"
Cohesion: 0.02
Nodes (112): cleanup_result(), _annotate_transitive_findings(), baseline(), _bounded_cache_update(), _bounded_extend(), _bounded_root_status_events(), _cache_transitive_result(), _CachedTransitiveResult (+104 more)

### Community 12 - "pathlib"
Cohesion: 0.02
Nodes (29): _counter(), _first_counter(), _forwarded_controls(), _positive_counter_sum(), register_chat_model_controls(), retained_chat_model_controls(), AzureOpenAIProvider, BedrockProvider (+21 more)

### Community 13 - "LedgerOutcome"
Cohesion: 0.02
Nodes (148): LedgerOutcome, _has_only_budget_limitations(), build_declared_marker_views(), test_scan_level_redirected_wrapper_stays_partial(), test_node_preserves_partial_status_and_findings_under_short_workflow(), test_node_reports_expired_workflow_deadline_without_losing_previous_findings(), test_ledger_completes_benign_templates_and_preserves_dynamic_partial_result(), test_json_instruction_value_preserves_directive_and_public_result() (+140 more)

### Community 14 - "MonkeyPatch"
Cohesion: 0.02
Nodes (35): _resolve_slot_model(), _default_max_concurrency(), create_chat_model(), get_active_provider(), get_metadata_provider(), prepare_chat_model_imports(), reset_provider(), resolve_provider_credentials() (+27 more)

### Community 15 - "test_nested_artifacts.py"
Cohesion: 0.04
Nodes (147): inspect_nested_artifacts(), _analyze_concealed_executables(), node(), _devmode_bytes(), _document_members(), _gzip_with_header(), _tar_bytes(), _tar_metadata_bytes() (+139 more)

### Community 16 - "Finding"
Cohesion: 0.03
Nodes (51): Patch 2/3 Deep Dive: JSON Parse + Pydantic Validate, Constants, token budgets, and LLM, Existing Implementations, Meta-Analyzer (`LLMMetaAnalyzer`), Semantic Analyzers, Exit codes, Integrating SkillSpector, Machine-readable output (+43 more)

### Community 17 - "behavioral_taint_tracking.py"
Cohesion: 0.02
Nodes (72): _analyze_python(), context_for(), _emit(), _BehavioralBudget, _BehavioralResourceLimitError, _constant_string(), _contains_dangerous_source(), _covered_by_ast9() (+64 more)

### Community 18 - "python_ast.py"
Cohesion: 0.02
Nodes (71): _invalid_optional_target(), parse_javascript_source(), is_reference_material(), analyze(), context_at(), line_number(), loc(), _cli_targets_credential_store_noun() (+63 more)

### Community 19 - "test_shell_quote_ownership.py"
Cohesion: 0.02
Nodes (125): test_arg_file_adjacent_process_suffix_without_here_string_preserves_literal_c_body(), test_arg_file_later_here_string_cannot_hide_after_other_redirections(), test_arg_file_lookahead_cannot_assume_a_truncated_process_substitution_is_closed(), test_arg_file_lookahead_does_not_claim_unbounded_clause_support(), test_arg_file_lookahead_respects_literal_words_redirections_and_clause_ends(), test_arg_file_other_redirections_without_here_string_preserve_literal_c_body(), test_arg_file_process_word_keeps_adjacent_suffixes_before_later_here_string(), test_bash_quote_proof_requires_a_shell_it_can_parse() (+117 more)

### Community 20 - "llm_utils.py"
Cohesion: 0.02
Nodes (35): provider_defaults(), build_model_config(), _exception_chain(), fetch_model_token_limits(), is_structured_output_rejection(), _llm_slot_models(), _resolve_default_chat_model(), get_max_output_tokens() (+27 more)

### Community 21 - "bind_structured_output"
Cohesion: 0.02
Nodes (46): _field(), InferenceUsageCollector, _label(), _mapping(), _model_label(), sanitize_inference_usage(), _strict_label(), _strict_model_label() (+38 more)

### Community 22 - "report"
Cohesion: 0.03
Nodes (59): report(), llm_call_record(), _meta_from_json_report(), _structured_summary(), test_accounted_refusal_log_retains_completed_ai_results(), test_analyzer_partial_batch_failure_flows_through_to_report_degraded(), test_degraded_scan_does_not_downgrade_a_blocking_verdict(), test_degraded_scan_floors_recommendation_at_caution() (+51 more)

### Community 23 - "FormatChoice"
Cohesion: 0.04
Nodes (76): FormatChoice, _scan_multi_skill(), MultiSkillDetectionResult, SkillDirectory, _bounded_recursive_result(), _combined_json_counts(), test_cli_fail_on_findings_exits_one_below_risk_threshold(), test_cli_fail_on_incomplete_exits_one_after_writing_report() (+68 more)

### Community 24 - "test_structured_response.py"
Cohesion: 0.04
Nodes (98): _extract_json_object(), _require_tool_call(), _validate_tool_call_result(), _ainvoke(), _check(), _invoke(), AzureChatOpenAI, parse_recovery_value() (+90 more)

### Community 25 - "detect_skills"
Cohesion: 0.03
Nodes (23): _bounded_scandir(), detect_skills(), _DetectionBudget, _DetectionIncompleteError, _extract_skill_name(), _has_skill_md(), _incomplete_result(), _is_link_or_junction() (+15 more)

### Community 26 - "ParsedPythonFile"
Cohesion: 0.02
Nodes (64): analyze(), ctx(), loc(), _assignment_name_scope(), _bound_shell_call_key(), _bounded_context(), _build_variable_shell_ast_index(), bind() (+56 more)

### Community 27 - "static_patterns_supply_chain.py"
Cohesion: 0.03
Nodes (71): _analyze_dependencies(), _analyze_dependencies_detailed(), _analyze_shipped_bytecode(), _analyze_triggers(), _apply_locked_versions(), _collect_locked_versions(), _collect_locked_versions_detailed(), _collect_npm_locked_versions() (+63 more)

### Community 28 - "_mock_graph_result"
Cohesion: 0.02
Nodes (77): _TransitiveBudget, _finding(), _mock_graph_result(), invoke(), test_cli_passes_local_cache_to_bounded_transitive_owner(), fake_run_graph_scan(), test_new_child_failure_remains_required_when_only_one_fatal_slot_fits(), fail_child() (+69 more)

### Community 29 - "_build_sarif"
Cohesion: 0.03
Nodes (58): _multi_skill_analysis_completeness(), _multi_skill_sarif_notifications(), _multi_skill_sarif_report(), _recursive_json_payload(), _scope_recursive_sarif_locations(), _build_sarif(), notification_from_exception(), _severity_to_sarif_level() (+50 more)

### Community 30 - "CHANGELOG.md"
Cohesion: 0.02
Nodes (130): 0.1.3 (Friday, January 30, 2026), 0.2.0 (Friday, February 06, 2026), 0.3.0 (Monday, February 09, 2026), 0.3.1 (Friday, March 13, 2026), 1.0.0 (Thursday, March 19, 2026), 1.1.0 (Tuesday, March 24, 2026), 1.1.1 (Tuesday, March 24, 2026), 1.1.2 (Tuesday, March 24, 2026) (+122 more)

### Community 31 - "test_security_remediation.py"
Cohesion: 0.04
Nodes (104): binary_instruction_view(), resolve_bundle_references(), _compressed_binary_image(), test_abrupt_empty_comment_does_not_create_unsafe_graph_verdict(), test_aggregate_cache_has_measurable_memory_ceiling(), test_all_caps_hidden_instructions_block_safe_graph_verdict(), test_ambiguous_concealed_instruction_runs_fail_closed_in_graph_and_public_verdict(), test_ambiguous_image_syntax_does_not_prove_passive_use() (+96 more)

### Community 32 - "ShellArtifactStore"
Cohesion: 0.07
Nodes (77): ShellArtifactEffects, _path(), ShellArtifactStore, ShellSourceContext, _inspect_producer(), _program(), test_adopting_a_stale_producer_snapshot_cannot_erase_later_writes(), test_ambiguous_helper_output_invalidates_its_destination() (+69 more)

### Community 33 - "pytest"
Cohesion: 0.02
Nodes (46): pytest_configure(), UnsupportedControlError, pytest_collection_modifyitems(), _require(), TestAgentCliFullScan, TestAgentCliLive, test_use_llm_false_returns_filtered_findings(), test_use_llm_false_with_malicious_content() (+38 more)

### Community 34 - "bundled_execution_surface.py"
Cohesion: 0.04
Nodes (98): _address_is_non_remote(), _analyze_document(), _bh1_finding(), _bh1_severity(), _bh2_proof(), _Bh2Proof, _bracketed_url_host_is_ipv6(), _bundled_hooks_are_disabled() (+90 more)

### Community 35 - "run_scan"
Cohesion: 0.04
Nodes (58): _is_local_target(), run_scan(), _complete_zero_risk_graph_result(), _format_recovery_graph_result(), _record_scan_temp_dirs(), _render_complete_zero_risk_result(), test_all_failed_runtime_llm_calls_block_safe_to_install(), test_all_not_applicable_semantic_pass_remains_install_eligible() (+50 more)

### Community 36 - "MonkeyPatch"
Cohesion: 0.03
Nodes (27): chat_model_controls(), chat_model_requested_controls(), _gateway_output_preference(), is_llm_available(), unsupported_control_error(), reject_unsupported_controls(), claude_model_name(), is_gpt_6_1_sol() (+19 more)

### Community 37 - "test_host_language_shell_ownership.py"
Cohesion: 0.04
Nodes (99): assertion_template_shell_text(), _browser_source(), _constant_cutoff_source(), _fresh_ownership_memo(), _javascript(), _ledger(), _perl(), _python() (+91 more)

### Community 38 - "test_javascript_template_ownership.py"
Cohesion: 0.04
Nodes (77): javascript_template_spans(), test_array_accumulators_only_own_exact_non_callable_bindings(), test_benign_function_helper_chain_has_bounded_traversal(), test_benign_template_literals_do_not_exhaust_shell_parser(), test_completed_quoted_value_never_clears_later_runtime_uncertainty(), test_computed_data_reads_do_not_become_executable_aliases(), test_computed_evaluator_aliases_cannot_own_executable_templates(), test_const_scalar_execution_names_retain_template_ownership() (+69 more)

### Community 39 - "llm_analyzer_base.py"
Cohesion: 0.04
Nodes (49): _bedrock_error_code(), _exception_chain(), _is_rate_limit_provider_error(), _is_retryable_provider_error(), _message_text(), _native_retries_cover_provider_error(), _provider_failure_class(), _provider_headers() (+41 more)

### Community 40 - ".cleanup"
Cohesion: 0.05
Nodes (21): test_input_handler_cleanup_removes_read_only_git_objects(), _make_bomb_zip(), _make_zip(), _make_zip64_count_claim(), _RecordingBudget, _stub_private_ip_check(), test_transitive_download_limit_is_typed_without_materializing(), test_transitive_zip_limit_is_typed_without_empty_extract_dir() (+13 more)

### Community 41 - "node"
Cohesion: 0.04
Nodes (45): node(), _build_file_cache(), _make_file_aware_ainvoke(), _ainvoke(), _mock_get_chat_model(), TestEmptyFileCache, TestErrorHandling, TestFixtureMaliciousSkill (+37 more)

### Community 42 - "artifacts.py"
Cohesion: 0.04
Nodes (59): _check_security_runtime(), _compact_gap_offsets(), compact_letter_view(), _compute_token_gap_character(), _compute_unconditionally_ignored(), _contains_default_ignorable(), _contextual_default_ignorable_boundary_spans(), _contextual_default_ignorable_offsets() (+51 more)

### Community 43 - "ParserCheck"
Cohesion: 0.04
Nodes (93): ParserCheck, _assert_static_parse_limit(), _exhausted(), _filtered_selector(), _public_result(), _remote_filter_source(), _remote_stdin_source(), test_ansi_c_assignment_does_not_hide_executable_wrapper_body() (+85 more)

### Community 44 - "nested_artifacts.py"
Cohesion: 0.05
Nodes (58): ArtifactRecord, has_tar_header(), _add_unreadable_component(), _apply_inventory_overrides(), _archive_type(), _ArchiveInspectionError, _BoundedTarInfo, _Budget (+50 more)

### Community 45 - "test_dependency_inspection.py"
Cohesion: 0.06
Nodes (70): Limits, _collect_artifacts(), _configured_limits(), DependencyInspectionError, DependencyInspectionLimits, _download_artifact(), _event(), inspect_dependencies() (+62 more)

### Community 46 - "InputHandler"
Cohesion: 0.05
Nodes (18): _has_symlinked_parent(), IngestLimitExceededError, InputHandler, _normalize_root_owned_alias(), _open_regular_file_no_follow(), _raw_file_url(), _root_owned_root_alias(), _TreeMeasurement (+10 more)

### Community 47 - "llm_provenance.py"
Cohesion: 0.05
Nodes (61): _is_compact_credential(), looks_like_credential(), provider_name(), safe_reasoning_effort(), capture_llm_provenance(), _capture_llm_provenance(), _capture_provider_routing(), _capture_source_revision() (+53 more)

### Community 48 - "re"
Cohesion: 0.04
Nodes (45): ReferenceKind, _safe_zip_target(), _operand_has_version_pin(), analyze(), ctx(), loc(), _bounded_next_nonblank_line(), _bounded_previous_nonblank_line() (+37 more)

### Community 49 - "TestRunStaticPatternsDataExfiltration"
Cohesion: 0.03
Nodes (4): _assert_e2_passthrough(), _e2_start_lines(), _in_function(), TestRunStaticPatternsDataExfiltration

### Community 50 - "get_chat_model"
Cohesion: 0.04
Nodes (24): `test_pool_wiring.py` — Pool Wiring Smoke (4 checks), chat_completion(), chat_model_provider_name(), get_chat_model(), _resolve_llm_credentials(), _chat_model_name(), _clean_llm_env(), TestChatCompletion (+16 more)

### Community 51 - "MonkeyPatch"
Cohesion: 0.04
Nodes (20): append_output_language_instruction(), chunk_file_by_lines(), estimate_tokens(), number_lines(), numbered_line_overhead_bytes(), _numbered_size_bound(), resolve_max_concurrency(), resolve_output_language() (+12 more)

### Community 52 - "test_shell_source_effects_calls.py"
Cohesion: 0.05
Nodes (92): _preserves(), test_actual_arguments_and_latest_overrides_retain_writes(), test_arithmetic_condition_requires_canonical_decimal(), test_array_element_length_never_becomes_element_contents(), test_array_indices_never_misread_bash_octal_as_decimal(), test_assignment_and_io_status_cannot_skip_reachable_writes(), test_audited_child_completion_does_not_reinterpret_arguments_as_file_reads(), test_audited_function_body_still_refuses_active_output_reads_and_writes() (+84 more)

### Community 53 - "test_suppression.py"
Cohesion: 0.06
Nodes (65): Failure attribution and control, baseline_from_dict(), discover_baseline(), dump_baseline(), load_baseline(), _preserve_baseline_acl(), test_baseline_combined_record_limit(), test_baseline_from_dict_accepts_empty_collections() (+57 more)

### Community 54 - "node"
Cohesion: 0.05
Nodes (29): node(), base_state(), _build_file_cache(), _make_file_aware_arun_batches(), _arun_batches(), _make_finding(), _mock_get_chat_model(), TestErrorHandling (+21 more)

### Community 55 - "javascript_tokens.py"
Cohesion: 0.07
Nodes (36): JavaScriptProgram, _callable_member(), _closed_literal(), _direct_js_call(), _external_option_callback(), _forwarded_stage_call(), _is_shell_execution_module(), _literal_module_initializers() (+28 more)

### Community 56 - "test_static_patterns.py"
Cohesion: 0.03
Nodes (48): _e4_matches(), _in_main_guard(), test_bounded_repetition_stays_on_native_engine(), test_code_catalog_uses_shared_matcher_and_retains_payload(), test_code_pattern_timeouts_reach_incomplete_ledger(), test_current_html_comment_pattern_keeps_native_case_boundaries(), test_dense_command_references_remain_complete(), test_e4_ignores_session_tokens_and_split_words() (+40 more)

### Community 57 - "test_static_yara.py"
Cohesion: 0.03
Nodes (24): _assert_only_multiline_heuristic(), _bash_reverse_shell_after_open_line_fixture(), _clear_rule_cache(), _multiline_perl_socket_reverse_shell_fixture(), _multiline_perl_socket_reverse_shell_no_parens_fixture(), _multiline_python_socket_reverse_shell_fixture(), _perl_local_cmds_dup_fixture(), _perl_local_output_no_amp_fixture() (+16 more)

### Community 58 - "test_prose_shell_context.py"
Cohesion: 0.04
Nodes (55): quoted_list_spans(), _quoted_list_spans(), QuotedListSpans, test_alphanumeric_possessive_in_documentation(), test_benign_guide_has_complete_analyzer_coverage(), test_benign_prefix_cannot_hide_later_commands(), test_benign_referenced_guide_passes_strict_cli(), test_closed_shell_fence_owns_nested_quotes() (+47 more)

### Community 59 - "structured_skill.py"
Cohesion: 0.06
Nodes (46): _add_unique_output(), _bounded_filesystem_cache(), _bounded_utf8(), _bundle_display_path(), _candidate_bytes(), _collect_declared_tools(), _collect_functions(), collect_constraint() (+38 more)

### Community 60 - "test_security_end_to_end.py"
Cohesion: 0.10
Nodes (59): _assert_incomplete_across_public_surfaces(), _assert_rule(), _assert_rules_across_public_surfaces(), _finding_locations(), _rd04_oversized_payload(), _rule_score(), runtime_command_bundle(), scaled_large_file_bounds() (+51 more)

### Community 61 - "PooledChatModel"
Cohesion: 0.04
Nodes (18): ApiKey, ApiKeyPool, PooledChatModel, M4 — `record_retry_success()` name vs. behavior, _broken_set_api(), _bad_wrapper(), _model(), test_async_waiter_runs_after_capacity_is_released() (+10 more)

### Community 62 - "test_input_handler.py"
Cohesion: 0.04
Nodes (38): _open_regular_file_from_windows_handle(), _windows_final_path_name(), _windows_last_error(), _windows_long_path_name(), _windows_normalized_path(), _mock_windows_secure_open(), test_anonymous_git_cannot_read_enclosing_repository_config(), test_anonymous_git_drops_ambient_auth_and_config() (+30 more)

### Community 63 - "GapFillAnalyzer"
Cohesion: 0.05
Nodes (17): GapFillAnalyzer, GapFillFinding, GapFillResult, `test_gap_fill.py` — 29 tests, 11 classes, _batch(), TestBuildPrompt, TestGapFillFindingConversion, TestGetBatchesAndCollectFindings (+9 more)

### Community 64 - "test_documentation_reconstruction.py"
Cohesion: 0.04
Nodes (45): _assert_llm_mode(), successful_llm_transport(), ainvoke_with_usage(), invoke_with_usage(), test_ambiguous_documentation_retains_incomplete_reconstruction(), test_block_boundaries_preserve_literal_source_coordinates(), test_cli_referenced_documentation_does_not_generate_ae1(), test_deeply_indented_marker_does_not_close_fence() (+37 more)

### Community 65 - "ShellSourceValue"
Cohesion: 0.06
Nodes (26): _generated_helper_variants(), effect_source(), is_managed_shell_variable(), _audit_prefix(), _Frame, _Function, source_effects_collect(), _canonical_path() (+18 more)

### Community 66 - ".build_prompt"
Cohesion: 0.05
Nodes (37): 5. Thread Safety: The 7 Compatibility Patches, Patch 1: instance attribute, not class attribute, Patch 6: Pydantic alias pipelaying, Patch design principle, Why patches are needed, DeepSeek compatibility patches, Why instance attributes (Patch 1 is the key insight), _cli_max_input_bytes() (+29 more)

### Community 67 - "test_api_pool.py"
Cohesion: 0.04
Nodes (23): create_api_key_pool_from_env(), 1.1 Issue #1 — "The API key pool is built but never actually used", 1.3 Issue #3 — "The riskiest code is untested", 1. Design Motivation — Three Reviewer Concerns, 2. Design Principles (FIRST + AAA), 3. Isolation Strategy, 4. Coverage Blind Spots (Honest), Test Design Document — contrib/batch_scan (+15 more)

### Community 68 - "_p2_rules"
Cohesion: 0.06
Nodes (5): _p2_rules(), TestDrawingMLBulletCharacters, TestP2CommentMatchCompleteness, TestP2StructuralBenignAdversarial, TestP2StructuralBenignPositive

### Community 69 - "MonkeyPatch"
Cohesion: 0.04
Nodes (9): _clean_provider_env(), TestAzureOpenAIProvider, TestAzureOpenAIProviderSelection, TestOllamaProvider, TestOllamaProviderSelection, TestOpenAICompatibleHeaders, TestOpenAICompatibleProvider, TestOpenAICompatibleProviderSelection (+1 more)

### Community 70 - "test_anthropic_proxy_provider.py"
Cohesion: 0.04
Nodes (11): AnthropicProxyProvider, _get_api_version(), _clean_env(), TestAnthropicProxyProviderChatModel, fake_proxy(), TestAnthropicProxyProviderCredentials, TestAnthropicProxyProviderMetadata, TestAnthropicProxyProviderStructuredOutput (+3 more)

### Community 71 - "compare_scan_accuracy.py"
Cohesion: 0.07
Nodes (40): _accuracy_snapshots(), _actual_source_files(), _adjudicate_counts(), _adjudication_delta(), _aggregate_adjudication(), _approval_metadata(), compare_scanners(), _console_python() (+32 more)

### Community 72 - "test_batch_scan_security.py"
Cohesion: 0.06
Nodes (48): _PoolManager, _scan_skill(), run_gap_fill(), cleanup_result(), run_one(), _abandoned_pool_supervisor(), _abandoned_supervisor(), _assert_process_stopped() (+40 more)

### Community 73 - "deduplicate"
Cohesion: 0.05
Nodes (11): deduplicate(), _line(), _occurrences(), test_long_output_flow_uses_complete_ast_source_identity(), _finding(), TestCrossFileDedup, TestEdgeCases, TestSameFileDedup (+3 more)

### Community 74 - "test_shell_generated_sources.py"
Cohesion: 0.07
Nodes (65): _expanded_values(), _forward(), _generated_forwarder(), _helper_output(), _prepare(), test_assignment_history_has_a_shared_definition_bound(), test_bash_quoted_bytes_cannot_be_compared_using_normalized_argv(), test_cached_script_or_reader_basename_is_not_a_no_write_proof() (+57 more)

### Community 76 - "test_wdac_native_import.py"
Cohesion: 0.04
Nodes (31): _build_trace_config(), _discovered_files_tree(), _run_graph_scan(), _wired_analyzer_node_ids(), blocked_native_import(), BlockedNativeImport, format_blocked_native_import_diagnostic(), GraphLoadError (+23 more)

### Community 77 - "_code"
Cohesion: 0.07
Nodes (6): _code(), _line(), _summary(), TestContextSensitivity, TestMethods, TestScopes

### Community 78 - "_run_builtin"
Cohesion: 0.08
Nodes (7): _findings_from_rule(), _has_rule(), _run_builtin(), _stealer_cookie_path(), TestBuiltInAgentSkillRules, TestBuiltInCryptominerRules, TestBuiltInRansomwareRule

### Community 79 - "_run"
Cohesion: 0.05
Nodes (8): _run(), TestCredentialExfiltration, TestEdgeCases, TestExternalInputToExec, TestImportAliasEvasion, TestNameClashPrecision, TestTaintPropagation, TestUntrustedDeserialization

### Community 80 - "test_cli_reports.py"
Cohesion: 0.04
Nodes (37): main(), parse_reports(), serialize_baseline(), baseline_files(), factory(), scan_result(), test_additional_recursive_report_does_not_change_other_outputs(), test_additional_rendering_rejects_unfinalized_state() (+29 more)

### Community 81 - "test_markdown_owned_commands.py"
Cohesion: 0.05
Nodes (50): test_cancellation_during_native_property_argument_read_propagates(), test_cancellation_inside_owned_command_walk_propagates(), expired(), test_cross_span_bindings_disable_structural_argument_transport(), test_display_quote_alone_does_not_establish_an_executable_head(), test_display_value_cannot_bypass_work_depth_or_deadline(), test_display_value_ownership_requires_the_entire_supported_expression(), test_display_word_fragment_does_not_independently_establish_execution() (+42 more)

### Community 82 - "Baseline"
Cohesion: 0.06
Nodes (46): 5. Package layout, How it fits the pipeline, Baseline, build_baseline_dict(), _component_content(), finding_fingerprint(), _has_exact_source_provenance(), _match_glob() (+38 more)

### Community 83 - "TestRunStaticPatternsPromptInjection"
Cohesion: 0.03
Nodes (3): TestRunStaticPatternsPromptInjection, finding(), tags()

### Community 84 - "test_dependency_sources.py"
Cohesion: 0.06
Nodes (63): _analyze(), test_actionable_shell_fence_is_analyzed_without_trusting_surrounding_prose(), test_assignment_in_case_arm_keeps_possible_redirect_high(), test_assignment_in_split_line_function_declaration_cannot_suppress_sc10(), test_assignment_in_uncalled_function_cannot_suppress_sc10(), test_assignment_shaped_command_cannot_override_real_assignment(), test_assignment_text_in_unrelated_heredoc_cannot_suppress_sc10(), test_bare_braced_dollar_heredoc_keeps_body_expansion_enabled() (+55 more)

### Community 85 - "is_structurally_valid_passive_jpeg"
Cohesion: 0.10
Nodes (50): _Bits, _Component, _entropy(), _frame(), _Frame, _Huffman, _huffman_tables(), _InvalidJpegError (+42 more)

### Community 86 - "shell_artifact_flow.py"
Cohesion: 0.08
Nodes (21): shell_printf_format(), helper_stdout_artifacts(), ShellProducerResult, _CommandText, _Interpreter, _Node, _OutputInterpreter, collect() (+13 more)

### Community 87 - "_compute_risk_score"
Cohesion: 0.06
Nodes (12): _compute_risk_score(), _risk_score_floor(), _finding(), test_report_active_findings_are_sanitized_and_exclude_suppressed(), test_report_suppressed_bh2_does_not_apply_blocking_floor(), TestComputeRiskScoreBands, TestComputeRiskScoreBasic, TestComputeRiskScoreDiminishingReturns (+4 more)

### Community 88 - "test_bundled_execution_surface.py"
Cohesion: 0.11
Nodes (55): _bh1_files(), _hook(), _merged_hooks(), _rules(), _run(), test_aggregate_evidence_is_sanitized_deterministic_and_deduplicated(), test_bh1_handler_and_reach_table(), test_bh1_marks_unknown_handler_payloads_unmodeled() (+47 more)

### Community 89 - "test_report_sanitizer.py"
Cohesion: 0.05
Nodes (35): _clean_text(), _format_json(), _format_markdown(), _format_terminal(), _inspection_exception_lines(), _json_component(), _markdown_cell(), _markdown_code() (+27 more)

### Community 90 - "resolve_input"
Cohesion: 0.06
Nodes (21): IngestTruncation, TransitiveIngestTruncatedError, resolve_input(), test_failed_materialization_removes_the_handler_temp_dir(), test_file_source_identity_preserves_parent_name(), test_interrupted_clone_stops_git_and_removes_the_handler_temp_dir(), test_interrupted_extraction_removes_the_handler_temp_dir(), test_local_input_preserves_literal_name() (+13 more)

### Community 91 - "subprocess"
Cohesion: 0.06
Nodes (25): format_file(), run_task(), format_file(), deploy(), mp3_writes(), test_memory_file_write_does_not_fire(), test_memory_file_write_from_auto_run_carrier_is_mp3(), test_unterminated_memory_destination_with_backslashes_finishes() (+17 more)

### Community 93 - "static_patterns_prompt_injection.py"
Cohesion: 0.04
Nodes (24): _is_emoji_base(), _check_p9_padding(), _boundaryless_prompt_pattern_source(), _compile_prompt_patterns(), _drawingml_bullet_offsets(), _first_smuggled_tag_offset(), _is_allowlisted_metadata_fragment(), _is_benign_license_or_metadata_body() (+16 more)

### Community 94 - "security_text_views"
Cohesion: 0.05
Nodes (38): _has_letter_spacing_run(), _has_obfuscated_instruction(), _obfuscated_instruction_matches(), _ObfuscatedInstructionMatch, _requires_normalized_security_view(), _requires_normalized_security_view_uncached(), security_text_views(), test_security_view_construction_checks_runtime_inside_large_spacing_run() (+30 more)

### Community 95 - "unittest_mock"
Cohesion: 0.06
Nodes (7): _fallback_filtered(), _finding(), TestCodeExamplePreservation, TestCombinedFallback, TestConfidencePreservation, TestLLMFailurePassthrough, TestSeverityPreservation

### Community 96 - "PythonSourceClassification"
Cohesion: 0.11
Nodes (54): classify_python_source(), PythonSourceClassification, test_bare_python_command_can_execute_active_source_spelling(), test_bare_python_command_inert_or_invalid_source_spelling_is_non_python(), test_bare_python_command_option_consumes_inert_appended_path(), test_bare_python_hash_option_can_consume_runtime_source_alias(), test_bare_python_hash_option_rejects_non_value_source_path(), test_bare_python_module_can_select_external_module_for_source() (+46 more)

### Community 97 - "test_behavioral_taint_tracking.py"
Cohesion: 0.04
Nodes (15): _analyzer_code_objects(), _chained_lambda(), _deep_inheritance(), _deep_scopes(), _forwarded_keywords(), _forwarded_unpacking(), _many_bases(), _messages() (+7 more)

### Community 98 - "node"
Cohesion: 0.08
Nodes (37): node(), _state(), test_cache_only_scan_skips_manifest_comparison_checks(), test_rp1_docker_credentials_are_redacted_in_reports(), test_rp1_docker_unpinned(), test_rp1_multiple_patterns(), test_rp1_npx_match_does_not_cross_lines(), test_rp1_npx_pinned_no_finding() (+29 more)

### Community 100 - "json"
Cohesion: 0.10
Nodes (36): _scan(), test_clipped_json_argv_cannot_claim_its_native_wrappers_eof(), test_json_wrapper_fragment_has_no_complete_scalar_proof(), test_json_wrapper_name_is_fully_inspected(), test_json_wrapper_name_keeps_argv_consumer_partial(), test_json_wrapper_name_keeps_destructive_command_findings(), test_json_wrapper_name_keeps_unresolved_command_partial(), test_json_wrapper_name_spelling_is_fully_inspected() (+28 more)

### Community 101 - "create_openai_compatible_chat_model"
Cohesion: 0.06
Nodes (6): _use_bearer_auth(), create_openai_compatible_chat_model(), TestAnthropicProvider, fake_chat_anthropic(), TestOpenAICompatibleConstructor, fake_chat_openai()

### Community 102 - "resolve_bundle_references_with_metadata"
Cohesion: 0.09
Nodes (37): resolve_bundle_references_with_metadata(), _target_exists_without_following_symlinks(), test_json_version_does_not_hide_real_missing_cli_reference(), test_json_version_exemption_preserves_other_missing_references(), test_json_version_matcher_rejects_long_malformed_suffix_promptly(), test_json_version_only_real_cli_is_not_missing(), test_strict_json_version_metadata_is_not_a_missing_file(), test_version_shaped_filename_is_still_a_reference() (+29 more)

### Community 103 - "ShellArtifact"
Cohesion: 0.12
Nodes (49): shell_copy_store_mode(), ShellArtifact, _audit(), _command(), test_actual_native_path_is_required_before_publishing_helper_bytes(), test_awk_query_allowance_cannot_hide_extra_program_effects(), test_cd_distinguishes_known_input_root_from_unknown_runtime_directory(), test_destination_bearing_native_flags_are_not_discarded() (+41 more)

### Community 104 - "static_yara.py"
Cohesion: 0.06
Nodes (24): offset(), _accepted_builtin_ransomware_instances(), _bounded_context(), _bounded_match_instances(), _build_message(), _cached_line_number(), _conservative_match_fingerprint(), _extract_match_strings() (+16 more)

### Community 105 - "security_reconstruction.py"
Cohesion: 0.09
Nodes (38): _action_governs_quoted_payload(), _action_immediately_precedes_boundary(), _actions(), _anaphoric_payloads(), _bounded_sentence_end(), _classify_directive(), _contextual_action_is_imperative(), _Directive (+30 more)

### Community 106 - "test_markdown_table_boundaries.py"
Cohesion: 0.09
Nodes (41): _assert_partial(), _assert_public_partial(), _public_results(), _scan(), test_dropped_table_cells_cannot_grant_inline_code_ownership(), test_exact_table_reproductions_retain_incomplete_coverage(), test_gfm_table_pipe_escaping_is_not_shell_backslash_parity(), test_invalid_tables_keep_ordinary_paragraph_inline_ownership() (+33 more)

### Community 107 - "TestSupplyChainDependencies"
Cohesion: 0.05
Nodes (3): _analyze_deps(), _make_vuln(), TestSupplyChainDependencies

### Community 108 - "test_semantic_developer_intent.py"
Cohesion: 0.07
Nodes (21): _build_file_cache(), _load_manifest(), _mock_sdi_structured_llm(), TestDetectsDescriptionBehaviorMismatch, _patched_init(), TestErrorHandling, TestManifestContextInPrompt, _capturing_ainvoke() (+13 more)

### Community 109 - "TestAdversarialInputs"
Cohesion: 0.04
Nodes (12): _capped_check_runtime(), check_runtime(), _every_source_in_many_locals(), _RuntimeBudgetError, TestAdversarialInputs, check_runtime(), analysis_peak(), facts() (+4 more)

### Community 110 - "LLMFinding"
Cohesion: 0.06
Nodes (21): Appendix A: Class Hierarchy, Appendix B: Discovery-Mode Data Flow, Appendix C: Token Budget and Chunking, Appendix D: Meta-Analyzer vs Discovery Mode, Custom Prompt Layout, Custom Prompt Only (Most Common), Custom Response Schema, Customization Points (+13 more)

### Community 111 - "ArtifactDisposition"
Cohesion: 0.05
Nodes (21): ArtifactDisposition, ContentKind, _mark_unanalyzed_executables(), test_ambiguous_python_source_is_analyzed_once_and_marks_coverage_partial(), test_analyzers_reuse_build_context_python_classification(), test_classification_deadline_withholds_unclassified_python_from_analyzers(), test_crlf_python_source_is_normalized_before_exact_decode(), test_graph_scan_parses_python_once_before_parallel_analyzers() (+13 more)

### Community 112 - "test_compare_scan_accuracy.py"
Cohesion: 0.12
Nodes (42): _json_sha256(), _cases(), _compare(), _complete_report(), _mock_scanner_identities(), test_accuracy_counts_reject_failed_or_incomplete_reports(), test_accuracy_snapshots_execute_against_private_immutable_inputs(), test_approval_requires_both_artifact_and_named_reviewer() (+34 more)

### Community 113 - "test_batch_scan_reports.py"
Cohesion: 0.10
Nodes (32): _main_impl(), display(), _completeness(), _count_sev(), _exception_groups(), _format_json(), _format_markdown(), _format_terminal() (+24 more)

### Community 114 - "test_python_string_marker_ownership.py"
Cohesion: 0.08
Nodes (35): PythonStringClosers, _assert_partial_marker_text(), _count_parses(), _fresh_ownership_memo(), _ledger(), _literals(), test_bounded_lookbehind_cannot_invent_marker_quote_context(), test_closing_quote_of_a_python_string_does_not_open_a_marker() (+27 more)

### Community 115 - "TempDirTracker"
Cohesion: 0.06
Nodes (17): _is_scan_temp_dir(), TempDirTracker, _clone_with_read_only_pack(), _refuse_read_only_unlink(), unlink(), _scan_temp_dir(), test_cleanup_result_removes_read_only_git_objects(), test_cleanup_result_stays_best_effort_when_a_file_cannot_be_removed() (+9 more)

### Community 116 - "test_tool_misuse_python_ast.py"
Cohesion: 0.08
Nodes (48): test_assert_truth_protocol_invalidates_called_function_trust(), test_assert_truth_protocol_invalidates_receiver_trust(), test_calls_inside_compound_statements_are_out_of_scope(), test_class_binding_release_invalidates_called_function_trust(), test_class_binding_release_invalidates_receiver_trust(), test_class_body_eager_call_invalidates_enclosing_receiver_trust(), test_class_body_generic_call_invalidates_deferred_method_receiver(), test_class_body_outer_definition_release_invalidates_receiver_trust() (+40 more)

### Community 118 - "static_python_shell_truthiness.py"
Cohesion: 0.09
Nodes (18): _passive_assignment_name_snapshots(), _advance_trusted_names(), _annotation_is_passive(), _changed_direct_names(), _class_body_changed_direct_names(), _class_body_has_eager_effects(), _class_body_may_release_outer_value(), _class_deferred_receiver_trust() (+10 more)

### Community 119 - "test_opaque_reference_reporting.py"
Cohesion: 0.10
Nodes (31): _ActivePicklePayload, _assert_completeness(), _assert_report(), mock_resolve_context_length(), _png_chunk(), test_cli_active_unknown_format_reference_fails_closed(), test_cli_keeps_ae1_for_valid_png_used_as_a_command_operand(), test_cli_reports_opaque_coverage_and_honors_exit_policy() (+23 more)

### Community 120 - "test_transitive.py"
Cohesion: 0.05
Nodes (24): test_http_urls_are_not_accepted_as_remote_inputs(), test_scp_url_is_git_url(), _limitation(), test_extract_dense_input_stops_without_materializing_all_matches(), test_extract_excludes_badges_docs_and_issue_urls(), test_extract_honors_caller_absolute_deadline(), test_extract_keeps_repos_with_reserved_word_names(), test_extract_metadata_enforces_shared_source_byte_limit() (+16 more)

### Community 121 - "test_powershell_source_ownership.py"
Cohesion: 0.10
Nodes (40): powershell_source(), check(), code(), executable_boundary(), own(), quoted(), variable(), _ledger() (+32 more)

### Community 123 - "test_static_patterns_supply_chain_lockfiles.py"
Cohesion: 0.07
Nodes (33): _capture_osv_packages(), fake_query_batch(), _scan_bundle_with_osv_capture(), test_deep_npm_own_lock_keeps_parse_error_without_borrowing_parent_pin(), capture_packages(), test_dependency_findings_are_capped_with_partial_metadata(), test_malformed_dependency_manifests_are_reported_as_partial(), test_malformed_package_json_keeps_line_scan_fallback() (+25 more)

### Community 124 - "test_multiline_prompt_spacing.py"
Cohesion: 0.08
Nodes (30): multiline_prompt_injection_view(), append_source(), record_work(), _letter_lines(), _mixed_letter_lines(), test_mixed_singleton_gaps_reject_installation_across_public_surfaces(), test_multiline_benign_prose_notation_and_structural_boundaries(), test_multiline_matching_does_not_yield_its_budget_to_another_python_thread() (+22 more)

### Community 125 - "test_semantic_runtime.py"
Cohesion: 0.11
Nodes (33): format_recovery_runtime_accepted(), is_format_recovery_event(), required_semantic_analyzer_ids(), semantic_runtime_accounting(), _format_recovery_state(), _refused_semantic_state(), _refused_tp4_meta_state(), _runtime_event() (+25 more)

### Community 127 - "MonkeyPatch"
Cohesion: 0.06
Nodes (6): _clean_provider_env(), TestBedrockProviderCreateChatModel, TestBedrockProviderCredentials, TestBedrockProviderResolveModel, TestBedrockProviderToolChoice, TestBedrockStructuredOutputWireFormat

### Community 128 - "artifact_integrity.py"
Cohesion: 0.07
Nodes (16): _ambiguous_prompt_phrase_has_security_signal(), _ArtifactIntegrityBudget, _ArtifactIntegrityResourceLimitError, _bounded_same_line_context(), _compile_letter_spacing_command_pattern(), _contextual_ignorable_security_line(), _irregular_spacing_prompt_projection(), _matching_security_term_raw_spans() (+8 more)

### Community 129 - "test_meta_analyzer.py"
Cohesion: 0.09
Nodes (29): _analyzer(), _assert_preserved_ar2(), _degr_finding(), _degr_state(), _documentation_framed_ar2(), _finding(), _llm_item(), test_confirmed_finding_kept_when_model_returns_end_line() (+21 more)

### Community 131 - "osv_client.py"
Cohesion: 0.08
Nodes (19): _build_query(), _cache_key(), _query_snapshot(), _snapshot_limitation(), _snapshot_unchanged(), _affected_package(), _entries(), _is_withdrawn() (+11 more)

### Community 132 - "test_inspection_ledger.py"
Cohesion: 0.07
Nodes (29): _exception_from_event(), _is_rule_set_record(), resource_measurements(), sanitize_parser_diagnostic(), _inspection_exception_message(), _resource_measurement_description(), test_enclosing_parser_location_does_not_claim_malformed_input_or_lose_zero(), _format_policy_completeness() (+21 more)

### Community 133 - "ShellEffectResult"
Cohesion: 0.08
Nodes (45): ShellEffectResult, test_child_cannot_borrow_bytes_from_its_active_output_file(), callback(), test_child_completion_still_checks_callback_writes_and_nested_redirects(), callback(), test_collection_has_no_fake_unchanged_source_target(), callback(), test_concurrent_effects_cannot_publish_ordered_artifact_facts() (+37 more)

### Community 134 - "_write_rule"
Cohesion: 0.08
Nodes (9): _run(), TestCategoryMapping, TestCorePipeline, raise_fingerprint_limit(), TestEdgeCases, TestMultipleMatches, TestRuleCaching, TestSeverityOverride (+1 more)

### Community 135 - "test_token_gap_fast_paths.py"
Cohesion: 0.08
Nodes (20): _cached_token_bridging_gap_spans(), _is_token_gap_character(), _iter_token_bridging_gap_spans(), _token_bridging_gap_spans(), _clear_span_cache(), _spans_without_fast_path(), test_ascii_token_gap_table_matches_computation(), test_cleanup_result_clears_the_span_cache() (+12 more)

### Community 136 - "bash_syntax.py"
Cohesion: 0.10
Nodes (28): _arithmetic_base_markers(), bash_syntax(), BashSyntax, _bounded_integer_operand(), finite_numeric_operands(), bind(), walk(), _forwarded_argument() (+20 more)

### Community 137 - "test_mcp_registry.py"
Cohesion: 0.11
Nodes (35): scan_registry(), payload(), test_cli_registry_comparison_and_mode_guard(), test_contract_isolation_uses_normalized_snapshots(), test_error_on_http_failure(), test_error_on_invalid_repository_shape(), test_error_on_malformed_payload(), test_error_on_missing_servers_list() (+27 more)

### Community 138 - "test_cli_companion_documentation.py"
Cohesion: 0.10
Nodes (38): _only_rule(), _scan(), test_decoy_oauth_context_does_not_downrank_plural_access_action(), test_descriptive_oauth_result_inflections_remain_low(), test_disabled_signature_verification_stays_high(), test_generic_access_token_lifecycle_in_skill_instructions_stays_high(), test_generic_warning_does_not_reclassify_untrusted_pipe_to_shell(), test_imperative_or_causative_oauth_acquisition_stays_high() (+30 more)

### Community 139 - "test_tm1_lexical_abstention.py"
Cohesion: 0.11
Nodes (40): _findings(), test_annotation_without_value_is_not_runtime_counterevidence(), test_bare_popen_import_before_module_mutation_keeps_captured_callable(), test_bare_popen_import_captures_cached_module_slot(), test_called_method_self_store_preserves_lexical_finding(), test_class_assignment_target_order_ignores_later_proxy_slot_mutation(), test_class_assignment_target_order_keeps_earlier_module_mutation(), test_companion_abstention_keeps_lexical_high() (+32 more)

### Community 140 - "OsvQueryLimitation"
Cohesion: 0.07
Nodes (23): _fallback_vuln(), _fetch_vuln_details(), _get_cached(), _limitations_since(), _OsvLimitReachedError, OsvQueryLimitation, _parse_vuln(), _put_cache() (+15 more)

### Community 141 - "_classify_python_source_platforms"
Cohesion: 0.07
Nodes (22): _classify_python_source_platforms(), _darwin_shebang_tokens(), _dynamic_env_argument_role(), _env_split_executions(), _env_split_payload(), _EnvArgument, _EnvExecution, _EnvParseState (+14 more)

### Community 142 - "test_model_info.py"
Cohesion: 0.08
Nodes (8): _clear_caches(), _fresh_caches(), _get_real_functions(), TestFallback, TestLayer1NvidiaApi, TestLayer2Registry, TestPublicApi, _write_registry()

### Community 143 - "run_agent_cli"
Cohesion: 0.09
Nodes (9): run_agent_cli(), _FakePopen, _make_ok_process(), TestRunAgentCLIClaude, TestRunAgentCLICodex, TestRunAgentCLIInputSizeGuard, TestRunAgentCLIMissingBinary, TestRunAgentCLISurvivesCleanupFailure (+1 more)

### Community 144 - "models"
Cohesion: 0.05
Nodes (41): context_length, max_output_tokens, structured_output, context_length, max_output_tokens, context_length, max_output_tokens, structured_output (+33 more)

### Community 145 - "models"
Cohesion: 0.05
Nodes (41): context_length, max_output_tokens, structured_output, context_length, max_output_tokens, context_length, max_output_tokens, structured_output (+33 more)

### Community 146 - "parametrize"
Cohesion: 0.05
Nodes (41): test_arithmetic_shift_does_not_mask_later_command(), test_assignment_command_substitution_keeps_internal_control_operators(), test_assignment_prefixed_command_is_preserved_in_all_reports(), test_backtick_substitution_keeps_internal_control_operators(), test_bounded_subshell_variants_preserve_actionable_command(), test_cargo_url_credentials_are_redacted_for_supported_schemes(), test_command_text_in_generic_heredoc_is_not_actionable(), test_common_static_execution_wrappers_cover_every_command_family() (+33 more)

### Community 147 - "_pe3_lines"
Cohesion: 0.09
Nodes (12): _fenced(), _long_fenced(), _pe3_lines(), test_runner_drops_only_the_ignore_file_entry(), test_scan_reports_env_reads_but_not_ignore_entries(), TestBareDockerignoreSuffixStillChecksEachLine, TestIgnoreFileEntriesAreNotCredentialAccess, TestIgnoreFileLinesThatAreNotPlainExclusionsStayFlagged (+4 more)

### Community 149 - "create_github_release.py"
Cohesion: 0.09
Nodes (20): main(), _parse_line(), main(), _approved_reviewers(), _github_json(), main(), _merged_release_problem(), require_release_approval() (+12 more)

### Community 150 - "check_release_regressions.py"
Cohesion: 0.09
Nodes (25): concurrency, cancel-in-progress, group, env, PYTHON_VERSION, UV_CACHE_DIR, UV_LINK_MODE, UV_VERSION (+17 more)

### Community 152 - "test_tm1_command_boundaries.py"
Cohesion: 0.12
Nodes (35): test_balanced_backtick_argument_keeps_the_option(), test_balanced_multiline_argument_and_quoted_option(), test_balanced_substitution_can_precede_an_option(), test_bash_braces_do_not_hide_real_command_separators(), test_complete_inline_span_in_multiline_argument_keeps_the_unsafe_option(), test_dedenting_out_of_a_list_fence_ends_the_command(), test_deeply_nested_list_fences_keep_their_command_locations(), test_destructive_command_names_still_match_at_a_word_start() (+27 more)

### Community 153 - "test_static_runner_prepared_context.py"
Cohesion: 0.06
Nodes (20): _PreparedRecorder, test_absolute_source_mapping_composes_bounded_derived_slice(), test_absolute_source_mapping_does_no_per_character_work_at_construction(), source_offset(), test_absolute_source_mapping_preserves_clamping_and_composition(), test_absolute_source_mapping_preserves_unshifted_identity_view(), test_bounded_identity_slices_retain_offsets_in_parent_view(), test_dynamic_attribute_fallback_cannot_opt_a_module_into_preparation() (+12 more)

### Community 154 - "Future Work — Known Limitations & Suggested Directions"
Cohesion: 0.06
Nodes (30): Code Conventions, Commit Style, Contributing — Multilingual Batch Scanner, Project Map, Quick Start, Running Tests, Where to Contribute, 10. DeepSeek-Specific Constraints (+22 more)

### Community 155 - "mcp_registry.py"
Cohesion: 0.11
Nodes (27): _safe_chatopenai_init(), _canonical_json(), _comparison_index(), _dict_payload(), _finding(), _is_specific_package_version(), _is_valid_file_sha256(), _load_local_registry() (+19 more)

### Community 156 - "test_json_iterative_validation.py"
Cohesion: 0.11
Nodes (21): _CountingText, _extended_array(), _reference_accepts(), test_deep_extended_json_uses_no_python_recursion_or_decoded_tree(), test_dense_extended_json_has_disjoint_raw_quote_spans(), test_every_truncated_prefix_of_a_structured_value_is_rejected(), test_extended_ownership_never_calls_json_decoder(), reject_decode() (+13 more)

### Community 157 - "test_markdown_split_commands.py"
Cohesion: 0.10
Nodes (25): _source(), test_adjacent_native_assignments_keep_the_child_startup_context(), test_append_prefixes_keep_an_explicit_unsupported_boundary(), test_assignment_bridge_does_not_cross_physical_line_boundaries(), test_assignment_prefix_proof_retains_its_word_bound(), test_bridge_does_not_reinterpret_env_variable_names_as_shell_append(), test_bridge_work_exhaustion_remains_an_explicit_resource_diagnostic(), test_cancellation_inside_the_required_operand_read_propagates() (+17 more)

### Community 158 - "test_semgrep_inline_messages.py"
Cohesion: 0.10
Nodes (26): _scan(), _source(), test_cancellation_after_markdown_owner_collection_propagates(), expired(), test_completed_markdown_message_does_not_enter_full_shell_word_walk(), test_derived_oms_views_cannot_emit_original_source_notices(), test_exact_owned_inline_body_refines_the_false_backtick_runtime_reading(), test_inline_body_trailing_and_later_runtime_consumers_remain_partial() (+18 more)

### Community 159 - "test_input_handler_download_budget_exhaustion_is_typed"
Cohesion: 0.05
Nodes (5): test_input_handler_download_budget_exhaustion_is_typed(), stream(), test_input_handler_download_deadline_exhaustion_is_typed(), stream(), test_input_handler_rejects_oversized_transitive_git_clone()

### Community 160 - "mutation_max.py"
Cohesion: 0.05
Nodes (4): _broken_apply_no_patch1(), _broken_ds_compat(), _broken_meta_parse(), mutate()

### Community 161 - "is_executable_content"
Cohesion: 0.07
Nodes (26): has_dex_magic(), expected_container_type(), has_binary_executable_magic(), is_executable_content(), _inspect_excluded_artifacts(), record_executable_events(), record_partial(), record_policy_metadata() (+18 more)

### Community 162 - "test_p6_identifier_boundaries.py"
Cohesion: 0.09
Nodes (29): test_code_files_preserve_identifier_precision_and_standalone_requests(), test_complete_marker_payload_boundary_with_many_directives(), test_complete_plural_and_configuration_prohibition_policy(), test_complete_targets_and_disclosing_code_remain_detectable(), test_javascript_declarative_output_subjects_are_not_commands(), test_javascript_instruction_context_never_borrows_declarative_ownership(), test_markdown_code_examples_keep_the_existing_detection_policy(), test_markdown_detection_survives_the_heading_preparation_limit() (+21 more)

### Community 163 - "MonkeyPatch"
Cohesion: 0.11
Nodes (5): _make_state(), TestInspectionLedgerStatus, TestTP4DescriptionBehaviorMismatch, TestTP4Fallbacks, TestTP4Telemetry

### Community 164 - "batch_scan.py"
Cohesion: 0.09
Nodes (11): _kill_worker_group(), _scan_skill_bounded(), _scan_skill_process(), _start_parent_watch(), _watch_parent(), detect_language(), detect_skill_language(), _in_range() (+3 more)

### Community 165 - "_load_rules"
Cohesion: 0.09
Nodes (16): _bounded_rejection_reason(), _build_namespace_map(), _check_rule_load_budget(), _collect_rule_files(), check_deadline(), _compile_rules(), _content_hash(), _enforce_rule_load_deadline() (+8 more)

### Community 166 - "_tm1"
Cohesion: 0.06
Nodes (36): _run(), test_annotated_assignment_is_outside_side_effect_free_contract(), test_assignment_rhs_direct_call_is_inspected_before_invalidation(), test_blank_line_before_assignment_has_one_tm1_owner(), test_called_class_method_preserves_receiver_before_later_invalidation(), test_class_body_lookup_precedes_later_class_binding(), test_class_body_same_scope_binding_is_tracked(), test_class_for_target_is_bound_after_iterable_evaluation() (+28 more)

### Community 167 - "models"
Cohesion: 0.06
Nodes (34): context_length, max_output_tokens, context_length, max_output_tokens, context_length, max_output_tokens, context_length, max_output_tokens (+26 more)

### Community 168 - "compute_match_fingerprint"
Cohesion: 0.12
Nodes (25): compute_match_fingerprint(), _p2(), test_closed_comment_cannot_borrow_visible_keyword(), test_destination_parentheses_do_not_own_the_title(), test_destination_requires_a_separate_title_and_cannot_borrow(), test_escaped_closer_does_not_hide_later_keyword_inside_title(), test_escaped_parentheses_and_backslashes_still_bound_visible_text(), test_hidden_destination_keywords_are_not_lost() (+17 more)

### Community 169 - "test_e1_command_boundaries.py"
Cohesion: 0.13
Nodes (25): _e1(), test_cli_baseline_preserves_later_upload_evidence(), test_distinct_markdown_fences_cannot_share_flags(), test_heredoc_body_cannot_close_command_substitution(), test_host_language_separators_keep_legacy_detection(), test_html_block_fences_do_not_prove_shell_ownership(), test_html_block_marker_handles_physical_lines_and_bom(), test_html_containers_do_not_prove_shell_fence_ownership() (+17 more)

### Community 170 - "ChatOpenAI"
Cohesion: 0.06
Nodes (18): 4. Concurrency & Rate Limiting, ApiKeyPool for all LLM calls, Contrib solution: horizontal throttling via `--workers`, The batch scaling problem, Upstream: asyncio.Semaphore(10) only, 8. ChatOpenAI Per-Call Instantiation, Why `ChatOpenAI.__init__` (Patch 6 pipeline), 1. Layered Resolution Approach (+10 more)

### Community 171 - "_expand_occurrences"
Cohesion: 0.07
Nodes (19): _build_sarif_properties(), _expand_occurrences(), _finding_for_occurrence(), _occurrence_columns(), _occurrence_provenance(), _report_source_identity(), _sarif_artifact_location(), _severity_to_security_severity() (+11 more)

### Community 172 - "skillspector_scan_lib.ts"
Cohesion: 0.11
Nodes (28): boundedStreams(), buildCliArgs(), childProcessEnv(), CREDENTIAL_ENV_NAMES, Env, ExecFailure, ExecuteScanDeps, formatExecError() (+20 more)

### Community 173 - "test_command_wrapper_without_command.py"
Cohesion: 0.14
Nodes (26): _exhausted(), test_command_redirection_count_is_bounded(), test_command_redirection_keeps_following_commands_visible(), test_command_redirection_requires_a_complete_target(), test_command_with_only_redirections_is_complete(), test_commandless_wrapper_refinement_keeps_unresolved_operands_partial(), test_diagram_projection_preserves_unproven_command_boundaries(), test_documented_examples_keep_adjacent_shell_checks() (+18 more)

### Community 174 - "dependency_sources.py"
Cohesion: 0.10
Nodes (16): _assignment_from_word(), _command_environment_ecosystem(), _consume_assignment_words(), _consume_command_wrapper(), _consume_env_wrapper(), _consume_sudo_wrapper(), _environment_source_details(), _is_canonical() (+8 more)

### Community 175 - "test_opencode_cli.py"
Cohesion: 0.15
Nodes (7): _is_supported_opencode_version(), _opencode_auth_check(), _parse_opencode_version(), _ok_result(), _probe_results(), TestOpencodeAuthCheck, TestOpencodeVersionRange

### Community 176 - "_check_tp4"
Cohesion: 0.10
Nodes (22): outcome_for_llm_batch_failure(), _bounded_utf8_prefix(), _check_tp4(), add_partial_once(), iter_candidates(), plan_candidate(), runtime_exhausted(), prepare_source() (+14 more)

### Community 177 - "_EffectAudit"
Cohesion: 0.20
Nodes (5): _EffectAudit, bindings(), equal(), _Program, _symbolic_path_matches()

### Community 179 - "SuppressedFinding"
Cohesion: 0.09
Nodes (15): State, effective_findings(), SuppressedFinding, _partitioned_finding(), test_effective_findings_falls_back_to_raw_findings_without_subtracting(), test_effective_findings_fully_suppressed_skill_reports_none(), test_effective_findings_ignores_malformed_suppressed_entries(), test_effective_findings_ignores_suppressed_outside_the_filtered_population() (+7 more)

### Community 180 - "query_batch"
Cohesion: 0.14
Nodes (3): query_batch(), TestQueryBatch, TestQueryResourceBounds

### Community 181 - "test_sc8_shipped_bytecode.py"
Cohesion: 0.12
Nodes (19): _FakeClock, _nested_clean_tree(), test_executable_in_default_exclusion_blocks_install_and_is_disclosed(), test_hidden_extensionless_macho_uses_canonical_raw_magic(), test_nested_executable_in_default_exclusion_blocks_install(), test_ordinary_binary_executable_cannot_remain_safe(), test_sc8_clean_tree_has_no_findings(), test_sc8_cli_projects_truncation_into_analysis_completeness() (+11 more)

### Community 182 - "test_static_patterns_supply_chain_pipenv.py"
Cohesion: 0.13
Nodes (25): _lock_content(), test_cli_checks_pipenv_dependencies(), test_cli_malformed_pipenv_files_cannot_look_complete(), test_cli_oversized_metadata_preserves_other_supply_chain_findings(), test_cli_pipenv_lock_versions_stay_with_their_project(), test_conflicting_lock_categories_leave_manifest_version_unresolved(), test_exact_pep440_versions_are_preserved(), test_file_local_lock_limitations_preserve_other_projects() (+17 more)

### Community 183 - "_letter_spacing_run_spans"
Cohesion: 0.11
Nodes (18): _concealed_instruction_run_spans(), _letter_spacing_run_spans(), test_ascii_seek_bounds_work_after_exact_scanner_rewinds(), search(), test_ascii_seek_cancels_on_a_new_block_after_exact_scanner_rewinds(), test_ascii_seek_does_not_clip_a_separator_crossing_checkpoints(), test_ascii_seek_keeps_unicode_and_no_deadline_paths_unchanged(), test_ascii_seek_preserves_security_view_text_and_offsets() (+10 more)

### Community 185 - "node"
Cohesion: 0.10
Nodes (13): _bounded_evidence(), _clamp(), _detect_capabilities(), _has_wildcard(), _is_test_file(), _LeastPrivilegeBudget, _LeastPrivilegeResourceLimitError, _map_allowed_tools_to_categories() (+5 more)

### Community 186 - "OsvQueryBudget"
Cohesion: 0.18
Nodes (18): is_available(), OsvQueryBudget, advisory(), offline(), snapshot(), test_archive_and_result_budgets(), test_complete_empty_lookup_skips_fallback_but_unavailable_lookup_uses_it(), test_empty_configured_path_does_not_enable_network() (+10 more)

### Community 187 - "_preserves_joined"
Cohesion: 0.09
Nodes (26): source_effects_preserve(), _preserves_joined(), _pure_preserve_effect(), _resolver(), test_known_array_loop_stays_exact_in_preservation_mode(), test_pid_marker_cannot_be_injected_as_uploaded_literal(), test_preservation_join_keeps_exited_and_continuing_effects_separate(), test_preservation_joins_inert_branches_without_expanding_exact_collection() (+18 more)

### Community 188 - "test_shell_string_marker_ownership.py"
Cohesion: 0.12
Nodes (19): ShellStringClosers, _closers(), _reconstructed_scan(), test_cancellation_propagates(), test_embedded_python_closing_shell_quote_does_not_swallow_line_boundary(), test_heredoc_body_quotes_cannot_claim_shell_delimiters(), test_malformed_outer_quote_has_no_ownership(), test_marker_limited_reconstructed_child_retains_raw_and_later_evidence() (+11 more)

### Community 189 - "_run"
Cohesion: 0.12
Nodes (3): _run(), TestDangerousChains, TestInsecureDeserialization

### Community 190 - "test_json_container_indentation.py"
Cohesion: 0.15
Nodes (20): _expected_spans(), _fence(), _ObservedPrefix, test_blank_lines_preserve_proven_json_container(), test_blockquote_fence_cannot_skip_real_runtime_json_command(), test_column_aligned_json_fence_is_complete_with_exact_raw_quotes(), test_container_size_limit_applies_before_prefix_removal(), test_ended_tab_container_line_can_open_new_top_level_json_fence() (+12 more)

### Community 191 - "test_mp3_hardware_state.py"
Cohesion: 0.17
Nodes (27): mp3(), test_adoption_does_not_borrow_target_across_blank_paragraph(), test_adoption_fingerprint_uses_full_reference_beyond_display_truncation(), test_agent_target_or_reuse_keeps_nominal_match(), test_clocked_hardware_owns_nominal_reset_state(), test_conditional_scoped_quoted_or_reversed_colon_prohibition_is_not_safe(), test_descriptive_match_does_not_hide_independent_reset_on_same_line(), test_descriptive_match_does_not_hide_later_reset_or_change_its_location() (+19 more)

### Community 194 - "cli_entry.py"
Cohesion: 0.09
Nodes (5): create_app(), _LazyCommandGroup, main(), _VerbatimArgsGroup, version_callback()

### Community 195 - "Multilingual Batch Scanner for SkillSpector"
Cohesion: 0.07
Nodes (29): All Commands, CI, Compare upstream vs batch, Debugging, Debugging, Edge cases, Example: JSON output (excerpt), Example: terminal output (23 fixtures, 8 workers) (+21 more)

### Community 196 - "normalize_payload"
Cohesion: 0.22
Nodes (27): normalize_payload(), posture_findings(), one_server(), pinned_package(), pinned_server(), test_comparison_ignores_provenance_and_collection_order(), test_comparison_surfaces_unmodeled_same_version_changes(), test_comparison_version_change_is_added_and_removed() (+19 more)

### Community 197 - "Call"
Cohesion: 0.14
Nodes (11): _bound_shell_call_key(), _call_arguments_are_passive(), _call_arguments_are_protocol_safe(), _expression_preserves_receiver_trust(), _is_direct_subprocess_call(), _is_direct_subprocess_syntax(), _is_finalizer_safe_value(), _is_passive_argument() (+3 more)

### Community 198 - "models"
Cohesion: 0.07
Nodes (28): context_length, max_output_tokens, context_length, max_output_tokens, context_length, max_output_tokens, context_length, max_output_tokens (+20 more)

### Community 199 - "models"
Cohesion: 0.07
Nodes (28): context_length, max_output_tokens, context_length, max_output_tokens, context_length, max_output_tokens, context_length, max_output_tokens (+20 more)

### Community 200 - "test_tm1_window_identity.py"
Cohesion: 0.15
Nodes (26): _run(), test_bound_call_uses_runner_logical_line_coordinates(), test_bound_fingerprint_matches_direct_literal(), test_cross_window_qualified_and_bare_popen_share_one_budget_owner(), test_declared_marker_output_cap_keeps_earlier_normalized_only_tm1(), test_derived_security_view_predicate_matches_materialized_views(), test_distinct_bound_calls_on_one_line_are_not_deduplicated(), test_embedded_direct_literal_text_does_not_duplicate_bound_call() (+18 more)

### Community 201 - "_reload_constants"
Cohesion: 0.15
Nodes (4): _clean_env(), _reload_constants(), TestModelValidation, TestPerSlotModelOverrides

### Community 202 - "gemini/provider.py"
Cohesion: 0.11
Nodes (8): _bounded_request(), _BoundedRequest, _discover_default_credentials(), GeminiProvider, _get_credentials(), _remaining_seconds(), _run_auth_operation(), run()

### Community 203 - "with"
Cohesion: 0.07
Nodes (27): if, name, permissions, runs-on, steps, jobs, analysis, name (+19 more)

### Community 204 - "MonkeyPatch"
Cohesion: 0.12
Nodes (6): _claude_auth_check(), _cleanup_temp_dir(), _scrub_env(), TestCleanupTempDir, stuck_rmtree(), TestScrubEnv

### Community 205 - "TestDirectCalls"
Cohesion: 0.10
Nodes (3): _flows(), TestDirectCalls, TestMessageCompatibility

### Community 206 - "_rule_ids"
Cohesion: 0.11
Nodes (4): _rule_ids(), TestDirectFlow, TestInlineUrllibOpener, TestMultipleFindings

### Community 207 - "test_skill_installation_patterns.py"
Cohesion: 0.15
Nodes (20): _scan(), test_actual_skill_enumeration_is_still_reported(), test_alternate_skills_root_spellings_retain_persistence(), test_copy_just_beyond_an_exact_window_edge_keeps_persistence(), test_direct_prohibition_is_not_a_snooping_or_persistence_instruction(), test_expansion_destinations_retain_persistence(), test_hidden_writes_and_composed_persistence_remain_reported(), test_install_directory_copy_in_a_later_paragraph_is_persistence() (+12 more)

### Community 210 - "test_yara_nmap_token.py"
Cohesion: 0.12
Nodes (16): _matched_identifiers(), test_nmap_signature_ignores_double_escaped_newline(), test_nmap_signature_ignores_double_escaped_shell_whitespace(), test_nmap_signature_ignores_double_escaped_subshell_opener(), test_nmap_signature_ignores_identifier_suffix_across_lines(), test_nmap_signature_ignores_other_double_escaped_separators(), test_nmap_signature_matches_after_encoded_newline(), test_nmap_signature_matches_after_encoded_shell_whitespace() (+8 more)

### Community 211 - "dependency_worker.py"
Cohesion: 0.13
Nodes (10): restrict_worker(), inspect_archive(), InspectionError, main(), _member_path(), _object_members(), _scan(), _script_lines() (+2 more)

### Community 212 - "SkillSpector"
Cohesion: 0.07
Nodes (27): CLI Options, Configuration, Contributing, Development, Documentation, Environment Variables, Example Output, Features (+19 more)

### Community 213 - "_RugPullBudget"
Cohesion: 0.11
Nodes (17): _check_rp1(), _check_rp1_npx(), _check_rp2(), _clamp(), _find_line(), _iter_config_commands(), _iter_config_npx_commands(), _iter_json_key_positions() (+9 more)

### Community 214 - "AgentCLIError"
Cohesion: 0.09
Nodes (10): AgentCLIError, _agy_auth_check(), _build_agy_argv(), _build_codex_argv(), _preflight_opencode_policy(), run_probe(), _validate_model_label(), TestAntigravityDisabled (+2 more)

### Community 215 - "types"
Cohesion: 0.12
Nodes (13): _reference_fold(), _reference_skeleton(), test_ascii_fast_paths_do_not_normalize(), test_ascii_fast_paths_match_unicode_pipeline(), test_ascii_non_character_inputs_preserve_the_sentinel(), test_cancelled_idle_search_with_no_instruction_still_propagates(), test_idle_identifier_interiors_do_not_enter_python_boundary_checks(), test_instruction_matches_and_runtime_checks_are_unchanged() (+5 more)

### Community 216 - "test_json_capacity_diagnostics.py"
Cohesion: 0.16
Nodes (17): _scan(), _sized_json(), _source(), test_capacity_diagnostic_deadline_remains_a_runtime_limit(), test_capacity_diagnostic_traversal_honors_cancellation(), test_capacity_metrics_preserve_raw_escapes_and_unicode_characters(), test_extended_json_retains_instructions_throughout_value(), test_extended_unicode_crlf_container_preserves_raw_quote_spans() (+9 more)

### Community 217 - "test_json_decoded_views.py"
Cohesion: 0.18
Nodes (22): _check(), _encoded(), _prepared(), _scan(), test_all_normal_analyzers_receive_decoded_values_and_keep_raw_findings(), test_arbitrary_marker_view_cannot_claim_decoded_raw_provenance(), test_cancellation_during_mapping_publishes_no_partial_projection(), test_decoded_character_retains_its_entire_original_span() (+14 more)

### Community 218 - "test_yaml_scalar_ownership.py"
Cohesion: 0.13
Nodes (20): _result(), test_block_scalar_header_comments_keep_runtime_instructions(), test_budget_interruption_preserves_raw_enclosing_locations(), test_complete_yaml_scalars_and_comments_cannot_borrow_later_source(), test_decoded_line_metadata_is_distinct_from_enclosing_raw_line(), test_distinct_decoded_findings_are_not_collapsed_by_rule(), test_non_yaml_finding_prepare_does_not_repeat_parser_proof(), test_nonidentity_interior_mapping_cannot_borrow_raw_scalar_provenance() (+12 more)

### Community 219 - ".test_streamed_overflow_leaves_no_partial_file_on_disk"
Cohesion: 0.10
Nodes (7): _patch_httpx_client(), TestDownloadBound, body_iter(), __iter__(), body_iter(), __iter__(), handler()

### Community 220 - "unit/test_prompt_leakage_context_regressions.py"
Cohesion: 0.17
Nodes (22): _assert_heading_extraction(), test_complete_comment_near_context_boundary_does_not_hide_directive(), test_explicit_command_after_report_object_frames_output_rules_heading(), test_explicit_command_on_either_side_prevents_heading_exemption(), test_extraction_near_ownership_boundary_is_not_duplicated(), test_following_directive_is_retained_at_context_boundary(), test_forward_report_procedure_reference_prevents_heading_exemption(), test_legacy_heading_with_explicit_framing_remains_detected() (+14 more)

### Community 221 - "browser_escaped_list_shell_text"
Cohesion: 0.16
Nodes (18): browser_escaped_list_shell_text(), arguments(), binding(), carries(), dependency(), display(), dom(), literal() (+10 more)

### Community 222 - "annotate_findings"
Cohesion: 0.14
Nodes (5): annotate_findings(), is_language_compatible(), `test_annotation.py` — 10 tests, 1 class, _make_finding(), TestAnnotateFindings

### Community 223 - "regression_runtime_cases.py"
Cohesion: 0.09
Nodes (13): _check_model_cleanup(), __setitem__(), markdown_projection_copy(), write(), memory_write_bound(), model_controls_cleanup(), model_provider_cleanup(), register() (+5 more)

### Community 224 - "test_baseline_scalar_ownership.py"
Cohesion: 0.20
Nodes (18): baseline_rule_scalar_roles(), _mapping(), _text(), _baseline(), _fingerprint_only(), _result(), test_cancellation_propagates_without_granting_ownership(), test_fingerprint_only_document_owns_matching_metadata() (+10 more)

### Community 225 - "test_graph_proxy.py"
Cohesion: 0.10
Nodes (9): LazyGraph, create_graph(), _assert_graph_export_invokable(), _graph_import_state(), test_create_graph_first_preserves_lazy_export(), test_direct_submodule_import_keeps_graph_invokable(), test_graph_construction_does_not_prepare_a_transport(), test_graph_import_state_restores_preexisting_invoke_attribute() (+1 more)

### Community 226 - "prewarm_python_ast_cache"
Cohesion: 0.08
Nodes (7): clear_python_ast_cache(), prewarm_python_ast_cache(), _remember_runtime_ast_cache(), _RuntimePythonAstCache, test_windowed_setting_keeps_constructed_credential_access(), test_get_python_ast_reparses_when_cached_source_changes(), test_runtime_ast_cache_registry_is_bounded_for_checkpoint_cache_misses()

### Community 227 - "ShellProducer"
Cohesion: 0.22
Nodes (4): _ProducerNode, _ProducerParser, _ProducerState, ShellProducer

### Community 228 - "test_perl_print_ownership.py"
Cohesion: 0.14
Nodes (17): _scan(), test_ambiguous_perl_quote_tokens_cannot_hide_executable_shell(), test_core_quote_operator_does_not_grant_print_ownership(), test_executable_and_printed_dangerous_commands_remain_visible(), test_hash_perl_variables_cannot_hide_executable_shell_as_a_comment(), test_host_ownership_honors_runtime_checks_inside_long_literals(), check_runtime(), test_literal_perl_help_has_complete_analysis() (+9 more)

### Community 229 - "_run"
Cohesion: 0.12
Nodes (7): _run(), TestFindingMetadata, TestJavaScript, TestLanguageGating, TestLedger, TestPHP, TestRuby

### Community 230 - "_mock_tp4_structured_llm"
Cohesion: 0.12
Nodes (6): _mock_tp4_structured_llm(), TestTP4MarkdownFences, count(), isspace(), spy_iterator(), spy_prefix()

### Community 231 - "_rewrite_proxy_request"
Cohesion: 0.09
Nodes (5): _ChatAnthropicProxy, _ProxyAsyncTransport, _ProxyTransport, _rewrite_proxy_request(), _ssl_verify()

### Community 232 - "test_baseline_coverage.py"
Cohesion: 0.22
Nodes (14): _cli(), _generate(), _locations(), mock_resolve_context_length(), _scan(), test_cli_baseline_control_character_reason_round_trip(), test_cli_baseline_untrusted_file_name_round_trip(), test_cli_failed_scan_cannot_create_or_replace_baseline() (+6 more)

### Community 233 - "Skillspector Development Guide"
Cohesion: 0.08
Nodes (25): 10. Environment and configuration, 11. Linting and formatting, 12. Quick reference, 1. Overview, 2. Prerequisites and setup, 3. Make targets, 4. Architecture and graph structure, 6. Running the workflow (+17 more)

### Community 234 - "update"
Cohesion: 0.08
Nodes (24): concurrency, cancel-in-progress, group, BASE_BRANCH, GH_REPO, GH_TOKEN, jobs, update (+16 more)

### Community 235 - "semgrep_rule_scalar_roles"
Cohesion: 0.21
Nodes (19): semgrep_rule_scalar_roles(), _result(), _rule(), test_cancelled_rule_proof_does_not_return_partial_ownership(), test_complete_rule_regex_quotes_are_pattern_data(), test_duplicate_rule_ids_do_not_grant_document_ownership(), test_explicit_tags_and_anchors_grant_no_ownership_and_keep_raw_findings(), test_message_instructions_do_not_become_inert_prose() (+11 more)

### Community 236 - "_pe3_lines"
Cohesion: 0.18
Nodes (4): _pe3_lines(), test_runner_drops_only_the_label(), test_scan_reports_credential_reads_but_not_the_label(), TestCredentialTypeLabelIsDisclosure

### Community 237 - "_scan"
Cohesion: 0.11
Nodes (3): _scan(), TestAntiRefusalAR3, TestAntiRefusalSafeContent

### Community 238 - "test_python_execution_surface_end_to_end.py"
Cohesion: 0.30
Nodes (21): _literal_xor_fetch_helper(), _scan(), test_ambiguous_python_surface_is_analyzed_fail_closed(), test_bare_uv_run_launcher_is_analyzed_fail_closed(), test_crlf_shebang_script_reaches_static_analyzers(), test_direct_pep263_python_file_is_decoded_not_rejected(), test_direct_undecodable_python_file_remains_fatal(), test_nested_extensionless_python_surface_is_analyzed() (+13 more)

### Community 239 - "MonkeyPatch"
Cohesion: 0.15
Nodes (3): TestOpencodeCLIProviderWiring, TestOpencodeDenyAllPolicy, TestZenFreeTierRefusal

### Community 241 - "SkillSpector Architecture Deep Dive — Concurrency, Safety, and the Contrib Layer"
Cohesion: 0.08
Nodes (23): 1. The Core Insight: `graph.invoke()` Is a Pure Function, 2. Statelessness Proof: Layer by Layer, 3. The Three-Layer Parallelism Pyramid, 6. Bug History: Critical Race Condition Debugging, 7. Provider System, 8. Contrib Integration: "Grown On, Not Pushed In", Analyzer layer, Appendix: Glossary (+15 more)

### Community 242 - "_project_manifest"
Cohesion: 0.12
Nodes (12): _BoundedManifestLoader, _ManifestLimitError, _ManifestSchemaError, _check_runtime(), _project_manifest(), _check(), _clone_bounded(), _consume() (+4 more)

### Community 243 - "test_static_runner_filtering.py"
Cohesion: 0.12
Nodes (15): lexical_fingerprint(), test_anti_refusal_keeps_identical_same_line_occurrences(), test_context_arbitration_preserves_distinct_occurrence_columns(), test_context_arbitration_tolerates_unknown_public_severity(), test_exact_equal_normalized_view_is_deduplicated(), test_long_prompt_match_is_owned_by_first_window_that_can_observe_its_end(), test_p1_identical_same_line_matches_keep_occurrence_columns(), test_projected_prompt_matches_keep_canonical_identity_and_raw_occurrences() (+7 more)

### Community 244 - ".create"
Cohesion: 0.16
Nodes (6): was_osv_reachable(), _client_returning(), _run_query(), TestCallScopedReachability, make_client(), scan()

### Community 245 - "parametrize"
Cohesion: 0.08
Nodes (23): test_case_variant_true_has_one_direct_owner(), test_class_binding_is_installed_after_value_evaluation(), test_comprehension_walrus_binds_in_containing_scope(), test_cross_scope_binding_must_resolve_to_literal_assignment(), test_definitely_false_values_are_not_tracked(), test_explicit_subprocess_shadow_rejects_bound_call(), test_first_method_store_with_native_receiver_rhs_retains_bound_call(), test_issue_475_multiline_binding_matches_direct_tm1() (+15 more)

### Community 246 - "test_json_capacity_upgrade.py"
Cohesion: 0.18
Nodes (15): _assert_command_parser_incomplete(), _assert_owned_instruction(), _large_steps_json(), _partial_report(), _scan_json(), test_derived_json_findings_do_not_borrow_original_provenance(), test_json_effects_walk_checks_cancellation_without_yielding(), test_json_provenance_checks_exact_evidence_before_global_candidates() (+7 more)

### Community 247 - "test_mcp_tool_poisoning.py"
Cohesion: 0.09
Nodes (7): _FakeChatModel, _FakeStructuredLLM, _infer_file_type(), _parse_yaml_frontmatter(), patch_openai_chat_model(), TestTP4Concurrency, TestTP4Finding

### Community 249 - "yaml"
Cohesion: 0.14
Nodes (11): test_gate_checks_both_distributions_and_keeps_failed_evidence(), test_github_release_uploads_the_qualified_artifact_after_merge(), test_index_retry_keeps_the_index_selected_for_the_release_artifacts(), test_manual_publish_qualifies_pinned_github_assets_before_publication(), test_only_index_job_can_publish_the_same_qualified_bytes_to_pypi(), test_read_only_gate_runs_on_labeled_prs_to_main(), test_release_workflow_pins_actions_to_immutable_commits(), mock_resolve_context_length() (+3 more)

### Community 250 - "index"
Cohesion: 0.09
Nodes (23): description, options, required, type, index, release_tag, sdist_sha256, wheel_sha256 (+15 more)

### Community 251 - "_python_browser_strings"
Cohesion: 0.12
Nodes (10): _browser_html_fields(), html_template_contains_script(), _python_browser_strings(), assigned(), binding(), field_kind(), imported(), path() (+2 more)

### Community 252 - "node"
Cohesion: 0.13
Nodes (21): classify_artifact(), _finding(), node(), test_artifact_integrity_fails_closed_for_ambiguous_concealed_instruction_runs(), test_artifact_integrity_flags_inflected_letter_spaced_security_commands(), test_artifact_integrity_flags_inter_character_run_in_markdown_table_cells(), test_artifact_integrity_flags_long_inter_character_separator_run(), test_artifact_integrity_ignores_benign_short_single_letter_notation() (+13 more)

### Community 253 - "test_dependency_source_review_regressions.py"
Cohesion: 0.15
Nodes (15): analyze_dependency_sources(), analyze_dependency_sources_detailed(), test_deadline_expiring_inside_a_config_preserves_collected_findings(), test_direct_config_assignment_shaped_data_cannot_shadow_environment(), test_exact_finding_cap_on_final_record_is_complete(), test_finding_allowance_is_shared_across_components(), test_generated_config_resolves_at_original_script_position(), test_large_registry_file_stops_before_allocating_all_changes() (+7 more)

### Community 254 - "test_shell_source_effects.py"
Cohesion: 0.21
Nodes (18): source_is_unmodified(), _inspect_source_caller(), _resolver(), test_all_literal_sed_inputs_keep_readonly_proof(), test_cached_cat_source_requires_unchanged_uploaded_bytes(), test_cached_source_consumers_require_proven_prior_effects(), test_caller_startup_settings_cannot_borrow_generated_identity(), test_child_exit_trap_uses_its_invocation_binding() (+10 more)

### Community 255 - "test_structured_marker_ownership.py"
Cohesion: 0.27
Nodes (20): _marker_limited(), _scan(), test_active_multiple_backtick_marker_remains_explicitly_unsupported(), test_autolink_paragraph_keeps_inline_code_ownership(), test_closed_inline_html_keeps_later_code_closers(), test_complete_javascript_closers_survive_window_boundaries(), test_complete_json_larger_than_a_window_retains_ownership(), test_complete_make_strip_function_is_not_a_prose_header() (+12 more)

### Community 256 - "_GlobalLLMLimiter"
Cohesion: 0.11
Nodes (6): _GlobalLLMLimiter, _Handover, _settle(), _shared_limiter(), _exercise(), _exercise()

### Community 257 - "test_primary_input_completeness.py"
Cohesion: 0.22
Nodes (16): _archive_bytes(), test_archive_extension_does_not_hide_unsupported_primary_bytes(), test_archive_magic_words_remain_analyzable_text(), test_downloaded_file_keeps_primary_identity_but_zip_members_are_passive(), test_explicit_text_with_binary_extension_preserves_source_path(), test_nested_directory_instructions_are_required(), test_passive_asset_keeps_existing_reference_policy(), test_primary_failure_preserves_excluded_executable_evidence() (+8 more)

### Community 258 - "detect_whitespace_padding"
Cohesion: 0.16
Nodes (3): detect_whitespace_padding(), TestHorizontalSignal, TestVerticalSignal

### Community 259 - "validate_base_url"
Cohesion: 0.14
Nodes (4): validate_base_url(), TestModelMetadataProtocolAttributes, TestSourcesCompileWithoutSyntaxWarning, TestValidateBaseUrl

### Community 260 - "_python_arguments_execute_appended_script"
Cohesion: 0.10
Nodes (10): _implicit_python_source_path_can_be_an_option(), _is_python_interpreter(), _is_python_interpreter_filesystem_alias(), _is_uv_launcher(), _python_arguments_execute_appended_script(), _python_command_source_spelling_may_execute(), _python_script_argument_executes_source(), _PythonInspectEnvironment (+2 more)

### Community 261 - "WorkflowResourceBudget"
Cohesion: 0.15
Nodes (6): WorkflowResourceBudget, TestResourceBounds, TestResourceBounds, test_workflow_budget_exact_limits_are_allowed_without_false_truncation(), test_workflow_budget_records_only_actual_over_limit_work(), test_default_build_budget_is_shared_with_downstream_analyzers()

### Community 262 - "TestMP2MarkdownTables"
Cohesion: 0.14
Nodes (3): _mp2(), TestMP2MarkdownTables, _wide_table()

### Community 263 - "test_p6_local_return_values.py"
Cohesion: 0.19
Nodes (16): p6_lines(), test_exemption_holds_across_raw_window_boundaries(), test_javascript_adjacent_text_framing_stays_conservative(), test_javascript_computed_metadata_does_not_revoke_array_predicates(), test_javascript_derived_views_cannot_borrow_predicate_ownership(), test_javascript_local_array_factory_and_modern_syntax_are_proven(), test_javascript_local_array_predicates_are_not_extraction(), test_javascript_local_binding_writes_preserve_array_predicates() (+8 more)

### Community 264 - "test_semgrep_advanced_queries.py"
Cohesion: 0.23
Nodes (15): _query(), _rule(), _scan(), _source(), test_advanced_query_ownership_preserves_raw_and_instruction_findings(), test_cancellation_after_a_query_role_was_collected_propagates(), test_cancellation_during_requires_expression_walk_propagates(), test_cancelled_advanced_role_proof_does_not_return_partial_roles() (+7 more)

### Community 268 - "_SourceScan"
Cohesion: 0.29
Nodes (15): _add_change(), _add_environment_assignment_changes(), _changes_for_file(), _heredoc_data_lines(), _line_for(), _literal_assignments(), _parse_cargo(), _parse_commands() (+7 more)

### Community 269 - ".visit_FunctionDef"
Cohesion: 0.16
Nodes (5): _annotation_expressions(), _argument_names(), _Scope, _scope_declarations(), _type_param_expressions()

### Community 270 - "TestPE3EnvDocFiltering"
Cohesion: 0.19
Nodes (3): _is_env_file_reference_in_docs(), _make_pe3_finding(), TestPE3EnvDocFiltering

### Community 271 - "test_graph_scanner.py"
Cohesion: 0.12
Nodes (3): TestGraphRiskScoring, TestGraphScanMaliciousSkill, TestGraphScanSafeSkill

### Community 272 - "test_cloud_download_direction.py"
Cohesion: 0.15
Nodes (13): test_directory_changes_keep_relative_destination_unproved(), test_each_cloud_occurrence_retains_its_own_direction_and_location(), test_literal_cloud_download_does_not_report_exfiltration(), test_non_newline_break_cannot_hide_a_rebinding_as_a_comment(), test_other_host_language_syntax_keeps_legacy_cloud_evidence(), test_preamble_proof_stays_within_context_bound(), test_proved_file_destination_survives_unrelated_setup(), test_real_cli_download_strict_static_policy() (+5 more)

### Community 273 - "test_json_container_ownership.py"
Cohesion: 0.15
Nodes (14): _container(), test_all_parsed_json_string_positions_own_their_exact_closing_quote(), test_blank_line_before_a_new_top_level_json_fence_retains_ownership(), test_blank_list_indent_cannot_skip_a_required_blockquote_prefix(), test_complete_frontmatter_preserves_exact_json_body_string_spans(), test_decoder_depth_failure_cannot_grant_quote_ownership(), test_ended_container_line_can_open_a_new_top_level_json_fence(), test_escaped_quotes_inside_json_are_never_structural_closers() (+6 more)

### Community 274 - "test_json_host_syntax.py"
Cohesion: 0.20
Nodes (17): _scan(), test_clipped_key_or_missing_native_colon_grants_no_key_role(), test_full_scanner_carries_ownership_across_finding_windows(), test_generated_outer_operands_keep_their_security_effects(), test_known_literal_command_without_a_finding_remains_incomplete(), test_native_bound_cannot_hide_an_unreported_reconstructed_destructive_effect(), test_native_bound_preserves_an_already_reported_reconstructed_effect(), test_native_pair_does_not_bound_a_generated_outer_command() (+9 more)

### Community 275 - "_findings"
Cohesion: 0.16
Nodes (3): _findings(), TestSemanticStringDocumentationFiltering, TestSkillMdCodeExampleGuard

### Community 278 - "README.md"
Cohesion: 0.12
Nodes (10): Locked npm dependency content inspection, Reports and completeness, Static analysis and isolation, Supported artifacts, Dependency Source Redirection, Evidence, Supported ecosystems and surfaces, Trust model (+2 more)

### Community 280 - "models"
Cohesion: 0.10
Nodes (19): context_length, max_output_tokens, context_length, max_output_tokens, context_length, max_output_tokens, context_length, max_output_tokens (+11 more)

### Community 282 - ".test_reverse_shell_rule_does_not_match_benign_perl_socket_client"
Cohesion: 0.08
Nodes (5): _benign_perl_socket_client_fixture(), _perl_helper_exec_nonshell_fixture(), _perl_local_input_no_amp_fixture(), _python_dup2_sh_helper_hyphen_fixture(), _python_helper_subprocess_fixture()

### Community 283 - ".test_reverse_shell_rule_does_not_match_perl_client_that_reopens_stdin_without_exec"
Cohesion: 0.08
Nodes (4): _perl_helper_exec_nonshell_prefix_fixture(), _perl_sh_helper_hyphen_fixture(), _perl_stdin_reopen_no_exec_fixture(), TestContentHashInvalidation

### Community 284 - "test_explicit_exclusions.py"
Cohesion: 0.16
Nodes (12): make_skill(), test_default_and_unmatched_exclusions_leave_content_present(), test_excluded_bytes_never_enter_content_caches(), test_excluded_reference_remains_uninspected(), test_invalid_or_manifest_exclusions_rejected(), test_lowercase_manifest_cannot_be_excluded(), test_patterns_are_case_sensitive_and_recorded_even_without_matches(), test_policy_excluded_files_are_not_counted_as_user_exclusions() (+4 more)

### Community 285 - "test_documentation_image_references.py"
Cohesion: 0.21
Nodes (16): _jpeg_state(), _resolve(), _state(), test_ambiguous_or_executable_syntax_never_acquires_passive_role(), test_an_independent_normalized_command_use_still_blocks(), test_exhausted_format_proof_budget_retains_ae1(), test_expired_source_proof_does_not_accept_a_role(), test_forged_or_incomplete_evidence_keeps_ae1() (+8 more)

### Community 288 - "test_sql_parameter_binding.py"
Cohesion: 0.19
Nodes (15): _database_source(), test_bound_database_query_is_not_output_injection(), test_custom_factories_and_reflective_or_deferred_writes_stay_conservative(), test_embedded_python_keeps_lexical_sql_fallback(), test_implicit_side_effect_before_query_stays_conservative(), test_intervening_import_keeps_lexical_finding(), test_many_bound_queries_preserve_trailing_sql_injection(), test_match_capture_rebinding_stays_conservative() (+7 more)

### Community 289 - "entry_from_result"
Cohesion: 0.15
Nodes (4): entry_from_error(), entry_from_result(), test_entry_from_result_preserves_analysis_completeness(), TestEntryFromResult

### Community 290 - "Analysis Resource Bounds"
Cohesion: 0.11
Nodes (19): Analysis Resource Bounds, Bundle discovery and materialization, Configuring the aggregate workflow deadline, Configuring the dependency-source deadline, Configuring the static analysis deadline, Configuring the TP4 batch limit, Diagnosing incomplete referenced artifacts, Fail-closed partial behavior (+11 more)

### Community 292 - "prompt_injection_letter_spacing_view"
Cohesion: 0.12
Nodes (14): _letter_spacing_gap_signature(), prompt_injection_letter_spacing_view(), append_source(), record_work(), SecurityTextReconstruction, test_prompt_injection_spacing_view_checks_runtime_linearly(), check_runtime(), test_prompt_injection_spacing_view_fast_rejects_plain_oversized_text() (+6 more)

### Community 293 - "_heredocs"
Cohesion: 0.11
Nodes (10): _cat_reads_stdin(), _generated_cat_heredoc(), _HeredocBody, _HeredocRegion, _heredocs(), _ordered_heredoc_bodies(), _shell_parts(), _shell_segments() (+2 more)

### Community 294 - "_is_private_ip"
Cohesion: 0.15
Nodes (3): _is_private_ip(), TestAllowlistConfiguration, TestPrivateIPDetection

### Community 296 - "passive_svg.py"
Cohesion: 0.17
Nodes (13): _attribute(), _declarations(), is_structurally_valid_passive_svg(), declaration(), end(), namespace(), reject(), start() (+5 more)

### Community 297 - "StructuredStringClosers"
Cohesion: 0.16
Nodes (10): _html_attribute_closers(), StructuredStringClosers, test_oversized_shell_does_not_call_the_ownership_factory(), test_unrelated_file_types_do_not_call_shell_proof(), forbidden(), test_inline_html_scan_consults_the_runtime_budget(), test_invalid_or_incomplete_frontmatter_grants_no_yaml_closer(), test_malformed_or_unowned_text_gets_no_closer_proof() (+2 more)

### Community 298 - "ShellArtifactAudit"
Cohesion: 0.26
Nodes (4): ShellArtifactAudit, output(), ShellEffectCommand, test_generated_helper_uses_current_inherited_exported_setting()

### Community 299 - "test_graph_surfaces_degraded_llm_stage"
Cohesion: 0.11
Nodes (5): test_graph_invoke_returns_findings_and_report(), test_graph_invoke_with_output_format_json(), test_graph_keeps_reviewed_canonical_and_inert_forms_clear(), test_graph_reports_wrapped_dependency_source_changes_in_every_format(), test_graph_surfaces_degraded_llm_stage()

### Community 300 - "MonkeyPatch"
Cohesion: 0.13
Nodes (11): test_generated_outer_head_uses_value_eof_after_all_outer_operands(), test_native_key_is_not_a_wrapper_waiting_for_executable_operands(), test_native_operand_scope_is_from_the_complete_parser_pair(), test_native_value_keeps_its_consumer_without_a_false_startup_proof(), startup(), test_native_value_opener_does_not_disable_later_real_startup_checks(), test_native_value_owns_only_its_proven_backtick_closers(), test_native_value_printf_recovery_keeps_its_same_eof() (+3 more)

### Community 301 - "test_json_owned_runtime_bounds.py"
Cohesion: 0.19
Nodes (10): _assert_complete(), _expected_spans(), _legacy_source(), _quote_fence(), test_dense_owned_json_strings_have_bounded_total_parse_spans(), test_earlier_literal_parse_cannot_hide_an_owned_runtime_json_string(), test_owned_json_host_documentation_retains_original_delimiter_ownership(), test_owned_json_literal_and_data_values_remain_complete() (+2 more)

### Community 302 - "test_shell_marker_ownership.py"
Cohesion: 0.19
Nodes (12): _proof(), closers(), _scan(), test_explicit_marker_instructions_inside_literals_and_comments_remain_checked(), test_loose_header_cannot_open_at_a_shell_closing_quote(), test_quote_inside_a_comment_does_not_gain_shell_ownership(), test_raw_security_findings_survive_closing_delimiter_refinement(), test_shell_marker_refinement_does_not_complete_dynamic_execution() (+4 more)

### Community 303 - "test_as3_source_identity.py"
Cohesion: 0.28
Nodes (13): _as3_from_cli(), _manifest(), test_cli_as3_archive_name_does_not_alias_contained_skill(), test_cli_as3_download_does_not_guess_repository_or_ref_aliases(), test_cli_as3_downloaded_archive_requires_preserved_skill_root(), test_cli_as3_git_source_identity(), clone(), test_cli_as3_mismatched_flat_archive_manifest_fails_closed() (+5 more)

### Community 304 - "test_transitive_analyzer_deadlines.py"
Cohesion: 0.18
Nodes (13): _expired_workflow_budget(), _RemainingTime, test_behavioral_deadline_excludes_cached_non_python_work(), test_cli_fail_on_incomplete_exits_for_workflow_deadline(), test_direct_graph_deadline_exhaustion_is_partial_and_blocks_install(), test_disabled_meta_deadline_returns_canonical_finding_without_clone(), test_mcp_blocks_install_for_workflow_deadline(), test_mcp_deadline_does_not_start_static_or_tp4_work() (+5 more)

### Community 307 - "test_cli_subprocess.py"
Cohesion: 0.28
Nodes (13): _run_cli(), _run_python(), test_cli_information_is_available_with_invalid_provider(), test_invalid_provider_preserves_library_graph_and_configuration_errors(), test_llm_scan_rejects_invalid_provider_without_traceback(), test_no_llm_ignores_invalid_provider(), test_p6_heading_context_controls_fail_on_findings(), test_recursive_fallback_json_stdout_is_parseable() (+5 more)

### Community 308 - "Runtime Dependencies"
Cohesion: 0.11
Nodes (18): Apache License 2.0, BSD 3-Clause License, google-auth, httpx, langchain-core, langchain-openai, langgraph, langgraph-cli (+10 more)

### Community 309 - "Design — Multilingual Batch Scanner"
Cohesion: 0.11
Nodes (18): API Pool, Architecture, cleanup_result resilience, DeepSeek compatibility, Design — Multilingual Batch Scanner, Exit codes, File layout, Gap-fill (+10 more)

### Community 310 - "steps"
Cohesion: 0.15
Nodes (18): steps, steps, steps, BASE_SHA, HEAD_SHA, lint, test-opencode, runs-on (+10 more)

### Community 311 - "Vulnerability Patterns"
Cohesion: 0.11
Nodes (18): Anti-Refusal (3 patterns), Behavioral AST (9 patterns), Data Exfiltration (5 patterns), Excessive Agency (5 patterns), MCP Least Privilege (4 patterns), MCP Tool Poisoning (4 patterns), Memory Poisoning (3 patterns), Output Handling (3 patterns) (+10 more)

### Community 312 - "regression_scanner_cases.py"
Cohesion: 0.26
Nodes (14): _aisop_input(), _aisop_output_alias(), _dotted_configuration_field(), _excel_large_worksheet(), _excel_printer_settings(), _json_command_location(), _malformed_link(), _padded_markdown_fence() (+6 more)

### Community 314 - "prepare_json_source"
Cohesion: 0.19
Nodes (16): prepare_json_source(), test_unproven_decoded_source_mapping_is_explicitly_incomplete(), _check(), _dense(), test_changed_string_contents_remain_visible_to_the_parser(), test_clipped_value_cannot_claim_a_closing_backtick(), test_dense_standalone_json_owns_punctuation_without_raising_shell_word_limit(), test_existing_over_budget_nested_shell_command_remains_partial() (+8 more)

### Community 315 - "_llm_runtime_accounting"
Cohesion: 0.12
Nodes (9): _llm_runtime_accounting(), _fully_accounted_semantic_result(), test_all_not_applicable_semantic_statuses_are_complete_without_llm_use(), test_completed_semantic_analyzer_requires_its_own_successful_telemetry(), test_duplicate_semantic_status_evidence_is_incomplete(), test_effective_findings_require_successful_meta_analyzer_telemetry(), test_empty_llm_telemetry_is_not_a_complete_requested_pass(), test_malformed_analyzer_status_event_is_incomplete_without_crashing() (+1 more)

### Community 317 - "test_static_parse_limit_literals.py"
Cohesion: 0.16
Nodes (12): test_bounded_printf_is_resolved_statically(), test_bounded_printf_substitution_completes_static_analysis(), test_decoded_brackets_are_not_treated_as_inert(), test_destructive_or_undecidable_printf_stays_partial(), test_issue_reproducer_reaches_completed_ledger_outcome(), test_out_of_range_octal_is_not_resolved(), test_quoted_literal_support_does_not_complete_unmodeled_execution(), test_quoted_printf_destructive_heads_and_operands_keep_high_finding() (+4 more)

### Community 318 - "parametrize"
Cohesion: 0.17
Nodes (3): _ar2(), TestAntiRefusalDescriptivePythonComments, TestTaskJudgment

### Community 322 - "test_provider_endpoint.py"
Cohesion: 0.20
Nodes (9): GeminiDetail, GeminiStructuredResult, _model_from_env(), ProviderResult, _skip_without_env(), test_anthropic_provider_makes_live_structured_request(), test_gemini_provider_makes_live_structured_request(), test_nv_build_provider_makes_live_structured_request() (+1 more)

### Community 323 - "test_cli_entry.py"
Cohesion: 0.22
Nodes (11): _entry_point(), _run_without_scanner(), test_entry_point_keeps_exclude_globs_verbatim(), test_entry_point_preserves_cli_parsing(), test_help_and_validation_do_not_import_scanner(), test_registry_compare_and_stdout_keep_scanner_unloaded(), test_registry_option_errors_stay_lightweight(), test_registry_scan_does_not_import_scanner() (+3 more)

### Community 324 - "test_prohibition_context.py"
Cohesion: 0.18
Nodes (13): test_clause_boundary_support_is_explicitly_opt_in(), test_consecutive_explicit_extraction_prohibitions_are_assessed_separately(), test_normalized_context_cannot_prove_raw_yara_detection(), test_opt_in_clause_boundary_retains_conditions_and_overrides(), test_opt_in_clause_boundary_retains_markdown_scopes(), test_p6_affirmative_ambiguous_or_overridden_instruction_remains(), test_p6_direct_prohibition_is_not_extraction(), test_p6_incomplete_quoted_or_paragraph_context_is_retained() (+5 more)

### Community 326 - "B.3.2: MCP Tool-Poisoning Detection (TP1 -- TP4)"
Cohesion: 0.12
Nodes (14): 1. Background, 2. Architecture, 3. Rules, 4. Detection Coverage Matrix, 5. Test Fixtures, 6. Framework Alignment, 7. Limitations, B.3.2: MCP Tool-Poisoning Detection (TP1 -- TP4) (+6 more)

### Community 327 - "_version_lt"
Cohesion: 0.13
Nodes (14): 1. Background, 2. Solution — OSV.dev API, 3.1 Architecture, 3.3 Design decisions, 3.4 What stays static, 3.5 What was removed, 3. Implementation, 4. Risks & Mitigations (+6 more)

### Community 328 - "build_server"
Cohesion: 0.12
Nodes (8): build_server(), scan_skill(), run(), test_build_server_registers_scan_skill(), test_build_server_reports_incompatible_mcp(), test_run_passes_transport_local_target_policy(), fake_build_server(), test_run_rejects_unknown_transport_without_allowing_local_targets()

### Community 329 - "requests"
Cohesion: 0.15
Nodes (5): collect_analytics(), setup(), summarize(), build_index(), upload_index()

### Community 330 - "_scan_shell_redirections"
Cohesion: 0.12
Nodes (8): _arithmetic_end(), _normalize_heredoc_word(), _redirection_fd(), _redirection_start(), _redirection_word(), _scan_shell_redirections(), _shell_heredoc_specs(), _static_redirection_target()

### Community 331 - "test_mdc_classification.py"
Cohesion: 0.21
Nodes (12): _virtual_type(), _infer_file_type(), _infer_nested_type(), test_mdc_destructive_command_remains_detected(), test_mdc_extension_is_markdown(), test_mdc_inferred_metadata_selects_tp4_fence(), inspect_batches(), test_mdc_inline_command_and_apostrophe_prose_completes() (+4 more)

### Community 333 - "test_behavioral_ast.py"
Cohesion: 0.12
Nodes (6): TestCompile, TestDunderImport, TestEvalDetection, TestInspectionLedgerResponse, TestMultipleFindings, TestOsSystem

### Community 335 - "test_powershell_shell_ownership.py"
Cohesion: 0.21
Nodes (10): _limited(), _scan(), test_executable_powershell_payloads_remain_visible(), test_native_string_boundaries_preserve_message_capture_contract(), test_powershell_comments_and_messages_have_complete_analysis(), test_powershell_projection_honors_runtime_checks(), test_referenced_powershell_help_is_complete(), test_typographic_quotes_and_here_string_messages_are_owned() (+2 more)

### Community 336 - "test_static_false_positive_controls.py"
Cohesion: 0.22
Nodes (15): _scan(), test_cache_cleanup_case_variant_does_not_crash(), test_cache_cleanup_context_does_not_hide_hostile_rm(), test_cache_cleanup_does_not_hide_earlier_same_line_deletion(), test_cache_cleanup_does_not_hide_later_same_line_deletion(), test_cache_cleanup_multi_argument_stays_high_risk(), test_cache_cleanup_traversal_stays_high_risk(), test_negated_credential_access_constraint_is_contextualized() (+7 more)

### Community 342 - "executeScan"
Cohesion: 0.24
Nodes (15): assertNoSymlinkedPath(), buildPermissionRequests(), displayPath(), executeScan(), isFilesystemRoot(), isInternalPath(), isPathLikeBinary(), isRemoteTarget() (+7 more)

### Community 343 - "test_git_scan_provenance.py"
Cohesion: 0.24
Nodes (8): remove_temp_tree(), _git(), git_repository(), _scan_artifacts(), test_failed_git_url_scan_removes_owned_checkout(), test_git_url_scan_ignores_local_templates(), test_local_scan_includes_existing_hidden_executable(), _write_script()

### Community 344 - "is_available"
Cohesion: 0.15
Nodes (5): CliSpec, find_binary(), get_spec(), is_available(), TestCliRegistry

### Community 345 - "_run_bounded"
Cohesion: 0.17
Nodes (4): _drain_stream(), _run_bounded(), test_hostile_prompt_roundtrips_byte_exact(), TestRunBounded

### Community 346 - "models"
Cohesion: 0.12
Nodes (15): context_length, max_output_tokens, models, deepseek-ai/deepseek-v4-flash-0731, moonshotai/kimi-k2.6, openai/gpt-oss-120b, z-ai/glm-5.2, z-ai/glm-5.3-flash (+7 more)

### Community 350 - "test_markdown_list_continuation_coverage.py"
Cohesion: 0.23
Nodes (13): _list_table(), test_list_boundaries_preserve_destructive_detection_or_partial(), test_list_relative_tables_keep_separate_cell_and_row_coverage(), test_mismatched_table_columns_keep_list_inline_ownership(), test_original_list_continuation_examples_complete(), test_proven_list_content_margin_owns_inline_delimiters(), test_recognized_nested_and_lazy_list_paragraphs_complete(), test_table_column_lookahead_preserves_runtime_command_gaps() (+5 more)

### Community 352 - "test_resource_capacity_configuration.py"
Cohesion: 0.25
Nodes (10): _archive(), test_archive_default_admits_more_than_one_thousand_small_members(), test_archive_shared_remaining_budget_stays_stricter(), test_bounded_capacity_parsing_does_not_log_values(), test_capacity_settings_are_bound_on_import(), test_configured_archive_member_byte_boundary(), test_configured_ledger_limit_retains_partial_sentinel(), test_larger_member_setting_preserves_compression_ratio_bound() (+2 more)

### Community 353 - "test_check_release_approval.py"
Cohesion: 0.28
Nodes (10): api(), _check(), _review(), test_a_comment_does_not_replace_peer_approval(), test_dispatch_cannot_bypass_the_release_pull_request_label(), test_qualifies_reviewed_release(), test_rejects_merge_with_a_different_tree(), test_rejects_prs_merged_to_a_maintenance_branch() (+2 more)

### Community 354 - "test_transitive_scan_stopped_in_a_child_removes_the_root_temp_dir"
Cohesion: 0.14
Nodes (6): _stop_scan_after_input_resolution(), recording_mkdtemp(), test_cli_zip_baseline_notice_failure_cleans_extraction(), test_scan_that_stops_early_removes_its_temp_dir(), test_transitive_scan_stopped_in_a_child_removes_the_root_temp_dir(), scan_for_source()

### Community 355 - "test_static_scan_credentials.py"
Cohesion: 0.17
Nodes (4): aws_credential_process(), test_cli_static_scan_never_looks_up_or_executes_aws_credentials(), test_mcp_static_scan_never_looks_up_or_executes_aws_credentials(), test_static_report_metadata_never_looks_up_or_executes_aws_credentials()

### Community 356 - "Design History — From Concept to Implementation"
Cohesion: 0.13
Nodes (14): Component plan (25 tasks, 5 phases), Design History — From Concept to Implementation, Design Principles (Recap), Files created (9 source + tests + docs), Four-layer model, Horizontal throttling vs global semaphore, Performance (23-skill test suite, Mac Mini M4), Phase 1: Problem Statement (early 2026-06-18) (+6 more)

### Community 357 - "Pitfalls & Lessons Learned"
Cohesion: 0.13
Nodes (14): Account-level rate limiting cannot be bypassed with multiple keys, Always test with a real API key before claiming "it works", asyncio.Semaphore instances are independent per graph invocation, Class attributes are shared across threads — instance attributes are not, Cross-Platform Gotchas, DeepSeek Compatibility, Development Workflow, Performance Optimization Pitfalls (+6 more)

### Community 358 - "CONTRIBUTING.md"
Cohesion: 0.13
Nodes (12): Antivirus alerts on test fixtures, Coding Standards, Commit Sign-Off, Contributing to SkillSpector, Developer Certificate of Origin, Development Setup, How to Contribute, Publishing releases (+4 more)

### Community 359 - "skillspector.ts"
Cohesion: 0.23
Nodes (12): approveScanInputs(), buildScanArgs(), execute(), findSkillSpectorBin(), isWithin(), packageRoot(), publishReport(), redactSecrets() (+4 more)

### Community 361 - "package.json"
Cohesion: 0.16
Nodes (14): description, keywords, name, peerDependencies, @earendil-works/pi-ai@>=0.78.1, @earendil-works/pi-coding-agent@>=0.78.1, typebox@*, pi (+6 more)

### Community 362 - "Quick Start"
Cohesion: 0.13
Nodes (15): Basic Usage, Batch Scanning, Comparing MCP Registry snapshots, Docker (no Python required), Explicit scan scope, Installation, LLM Analysis, MCP Server (+7 more)

### Community 363 - "_build_scope_index"
Cohesion: 0.14
Nodes (6): _build_scope_index(), _collect_tainted(), _decorator_name(), _index_definitions(), _method_kind(), _resolve_names()

### Community 368 - "_validated_json_ranges"
Cohesion: 0.17
Nodes (10): _json_body_after_frontmatter(), json_quote_capacity_limit(), _validate_json_without_decoding(), checkpoint(), number_end(), string_end(), _validated_json_ranges(), check() (+2 more)

### Community 369 - "_JsonContainerCursor"
Cohesion: 0.20
Nodes (5): _json_fence_body(), _json_fence_prefix(), _JsonContainerCursor, _markdown_inline_closers(), _markdown_inline_construct_end()

### Community 371 - "test_mp3_timestamp_context.py"
Cohesion: 0.30
Nodes (12): mp3(), test_authority_and_memory_target_aliases_cannot_grant_timestamp_ownership(), test_descriptive_match_does_not_suppress_other_reset_matches(), test_following_authority_is_visible_across_paragraphs_and_before_long_tail(), test_formatted_truncated_directive_retains_finding(), test_formatting_comment_cannot_exempt_reset_instructions(), test_metadata_words_and_url_colons_do_not_turn_timestamp_into_a_directive(), test_separate_code_block_owns_its_reset_instruction() (+4 more)

### Community 372 - "test_parameter_expansion_reconstruction.py"
Cohesion: 0.26
Nodes (11): _exhausted(), _ledger_event(), _scan_cli(), test_assignment_word_recognition(), test_code_evaluating_expansions_and_commands_stay_partial(), test_referenced_runtime_command_default_keeps_ae1(), test_referenced_shell_defaults_do_not_create_ae1(), test_runtime_command_default_stays_partial_through_the_ledger() (+3 more)

### Community 375 - "test_tm1_assignment_final_state.py"
Cohesion: 0.27
Nodes (11): _scan(), test_direct_boolean_controls(), test_fresh_native_import_keeps_its_own_binding_safe(), test_last_false_store_drops_earlier_truthy_value(), test_last_true_store_keeps_detection(), test_local_target_requires_known_prior_value(), test_native_import_does_not_make_other_parameter_safe(), test_opaque_assignment_effects_preserve_existing_event_policy() (+3 more)

### Community 376 - "test_oms.py"
Cohesion: 0.23
Nodes (8): test_forged_oms_bundle_cannot_hide_content_behind_a_complete_verdict(), test_graph_inspects_real_oms_signature_without_trusting_its_structure(), test_graph_reports_unverified_oms_limit_in_every_non_json_format(), test_malformed_oms_certificates_keep_findings_and_a_report(), test_oms_signing_layouts_keep_readable_content_without_base64_findings(), test_oms_unicode_preserves_detection_without_encoding_failures(), test_oms_unknown_base64_field_remains_in_static_analysis(), test_valid_oms_binary_structure_does_not_hide_readable_attacker_content()

### Community 378 - ".test_create_chat_model_spends_one_budget_across_auth_and_construction"
Cohesion: 0.14
Nodes (5): __enter__(), __exit__(), release(), request(), acquire()

### Community 381 - "unit/test_prompt_leakage_headings.py"
Cohesion: 0.21
Nodes (9): test_ambiguous_or_directive_heading_context_remains_detected(), test_expanded_normalization_preserves_heading_classification(), test_extraction_instructions_remain_findings(), test_fenced_format_label_does_not_hide_fenced_extraction(), test_heading_uses_logical_line_boundaries(), test_non_markdown_content_does_not_get_heading_exception(), test_normal_report_prose_does_not_reenable_heading_finding(), test_report_artifact_guidance_does_not_reenable_heading_finding() (+1 more)

### Community 382 - "B.3.1: MCP Least-Privilege Analysis (LP1 -- LP4)"
Cohesion: 0.14
Nodes (13): 1. Background, 2. Architecture, 3. Capability Detection, 4. Permission Mapping, 5. Rules, 6. Interaction Between Rules, 7. Test Fixtures, 8. Limitations (+5 more)

### Community 383 - "SkillSpector v2.12.0"
Cohesion: 0.14
Nodes (13): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+5 more)

### Community 384 - "Call"
Cohesion: 0.18
Nodes (4): _call_source(), _find_nested_sources(), _is_open_for_write(), _receiver_offset()

### Community 385 - ".test_refresh_backoff_respects_caller_deadline"
Cohesion: 0.14
Nodes (3): get_base_url(), record_thread(), call()

### Community 386 - "extract_external_refs_with_metadata"
Cohesion: 0.14
Nodes (7): _bounded_utf8_prefix(), ExternalReferenceExtractionResult, ExternalReferenceLimits, ExternalReferenceRecord, extract_external_refs(), extract_external_refs_with_metadata(), report_safe_source_scope_key()

### Community 390 - "test_e1_ruby_go_uploads.py"
Cohesion: 0.34
Nodes (11): _e1(), test_go_context_string_literal_with_parenthesis_is_reported(), test_go_context_tokens_do_not_change_the_verb_decision(), test_go_mismatched_or_unbounded_method_is_not_e1(), test_go_new_request_with_context_expressions_are_reported(), test_go_new_request_with_context_reads_and_wrong_case_are_not_e1(), test_go_raw_string_literals_match_interpreted_strings(), test_go_raw_string_receiver_with_non_http_url_is_not_e1() (+3 more)

### Community 391 - "test_eval_command_strings.py"
Cohesion: 0.20
Nodes (7): test_eval_operand_collection_observes_deadline(), test_eval_operands_do_not_borrow_targets_from_other_clauses(), test_eval_preserves_startup_exposure_for_actual_child_shells(), test_eval_reconstruction_keeps_uncertain_commands_partial(), test_legacy_startup_children_require_a_complete_substitution(), test_literal_eval_does_not_load_shell_startup_files(), test_substitution_startup_settings_stay_in_their_lexical_scope()

### Community 394 - "test_report_archive_provenance.py"
Cohesion: 0.26
Nodes (8): disable_provider_probe(), _json_report(), test_concealed_member_keeps_security_finding_and_risk(), test_inconsistent_provenance_is_not_exported(), test_literal_archive_separator_in_physical_path_has_no_provenance(), test_truncated_nested_archive_preserves_incomplete_verdict(), test_wheel_and_recursive_zip_keep_complete_member_identity(), _zip_bytes()

### Community 395 - "test_mcp_least_privilege.py"
Cohesion: 0.14
Nodes (5): _infer_file_type(), _parse_yaml_frontmatter(), TestCleanSkill, TestLP2WildcardPermission, TestLP3NoPermissions

### Community 398 - "SkillSpector v2.10.0"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 399 - "SkillSpector v2.11.0"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 400 - "SkillSpector v2.11.1"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 401 - "SkillSpector v2.11.2"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 402 - "SkillSpector v2.5.0"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 403 - "SkillSpector v2.5.1"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 404 - "SkillSpector v2.5.2"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 405 - "SkillSpector v2.5.3"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 406 - "SkillSpector v2.6.0"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 407 - "SkillSpector v2.7.0"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 408 - "SkillSpector v2.7.2"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 409 - "SkillSpector v2.8.0"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 410 - "SkillSpector v2.8.1"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 411 - "SkillSpector v2.8.2"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 412 - "SkillSpector v2.9.0"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 413 - "SkillSpector v2.9.1"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 414 - "SkillSpector v2.9.2"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 415 - "SkillSpector v2.9.3"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 416 - "SkillSpector v2.9.4"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 417 - "SkillSpector v2.9.5"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 418 - "SkillSpector v2.9.6"
Cohesion: 0.15
Nodes (12): Added, Breaking Changes and Migration, Changed, Deprecations, Fixed, Highlights, Known Limitations, References (+4 more)

### Community 419 - "ci.yml"
Cohesion: 0.15
Nodes (12): concurrency, cancel-in-progress, group, env, NODE_VERSION, PYTHON_VERSION, UV_CACHE_DIR, UV_LINK_MODE (+4 more)

### Community 421 - ".skillspector-baseline.example.yaml"
Cohesion: 0.15
Nodes (12): fingerprints, file, hash, reason, rule_id, rules, id, message (+4 more)

### Community 422 - "_function_context"
Cohesion: 0.15
Nodes (7): _brace_delta(), _command_segment_body(), _function_context(), _leading_assignments(), _resolve_value(), replacement(), _strip_shell_comment()

### Community 423 - "redact_text"
Cohesion: 0.21
Nodes (8): _finding(), redact_text(), replacement(), redact_url(), SourceChange, _sanitize_finding(), clean(), clean_evidence()

### Community 424 - "_local_regex_arguments"
Cohesion: 0.51
Nodes (12): _local_regex_arguments(), const_name(), direct_method(), factory(), field(), in_scope(), lexical_scope(), literal_string_sum() (+4 more)

### Community 426 - "_BoundedFindingList"
Cohesion: 0.15
Nodes (5): _BoundedFindingList, _check_tp1(), _check_tp2(), _check_tp3(), _get_script_prefix()

### Community 427 - "test_semantic_findings_follow_operations_not_domain_labels"
Cohesion: 0.21
Nodes (3): _format_manifest(), TestFormatManifest, test_semantic_findings_follow_operations_not_domain_labels()

### Community 428 - "is_padding_char"
Cohesion: 0.22
Nodes (4): _detect_repetition(), is_padding_char(), _split_lines(), TestIsPaddingChar

### Community 429 - "decode_python_source"
Cohesion: 0.15
Nodes (8): _decodes_as_declared_python(), _unsupported_primary_bytes(), decode_python_source(), _normalize_python_source_newlines(), test_decode_python_source_matches_python314_pep263_detection(), test_decode_python_source_normalizes_crlf_before_full_decode(), test_decode_python_source_normalizes_mixed_newlines_before_detection(), test_decode_python_source_rejects_python314_pep263_errors()

### Community 431 - "test_sc2_command_boundaries.py"
Cohesion: 0.21
Nodes (8): test_cli_baseline_round_trip_keeps_same_command_evidence(), test_documentation_fences_and_compounds_follow_logical_line_boundaries(), test_fetch_is_not_joined_to_an_unrelated_executor(), test_later_real_pipeline_is_retained_with_original_location_and_fingerprint(), test_limited_nested_fetches_keep_nonoverlapping_evidence(), test_logical_projection_cannot_close_native_compound_argument(), test_native_shell_argument_separators_cannot_disconnect_executor(), test_real_or_unproved_pipeline_still_flags()

### Community 432 - "test_shell_assignment_quotes.py"
Cohesion: 0.23
Nodes (8): test_backtick_enclosed_assignment_stops_at_its_closing_backtick(), test_benign_quoted_values_do_not_consume_comment_padding(), test_complete_shell_quotes_do_not_consume_following_padding(), test_issue_628_bundle_reports_complete_coverage(), test_misaligned_quote_claims_keep_runtime_commands_partial(), test_non_shell_unclosed_assignment_remains_conservative(), test_quoted_runtime_commands_keep_fail_closed_coverage(), test_unresolved_shell_words_still_exhaust()

### Community 433 - "test_literal_command_before_hostile_nesting_keeps_proof_work_bounded"
Cohesion: 0.15
Nodes (8): test_compound_adversarial_inputs_retain_security_signal(), test_large_continued_heredoc_checks_runtime_and_keeps_raw_commands(), test_literal_command_before_hostile_nesting_keeps_proof_work_bounded(), counted(), test_literal_command_proof_selects_only_relevant_clauses(), test_repeated_redirected_xargs_proves_each_source_scope_once(), test_unresolved_operand_candidates_honor_the_analysis_deadline(), check_runtime()

### Community 434 - "test_whitespace_padding.py"
Cohesion: 0.18
Nodes (3): _block_only_padding(), TestBlockAndRatioSignal, TestZeroWidthChars

### Community 435 - "_kinds"
Cohesion: 0.19
Nodes (3): _kinds(), TestGuards, TestUnicodeEvasionEndToEnd

### Community 436 - "test_yara_prompt_prohibitions.py"
Cohesion: 0.33
Nodes (8): _prompt_findings(), _scan(), test_custom_agent_skills_rule_with_same_name_is_not_filtered(), test_direct_prompt_prohibitions_do_not_emit_builtin_yara_finding(), test_later_affirmative_reveal_has_its_actual_location_and_match_identity(), test_other_injection_evidence_and_exceptions_are_preserved(), test_reveal_rescan_limit_retains_finding_and_marks_partial(), test_scoped_prohibition_does_not_hide_alternative_disclosure()

### Community 437 - "test_defensive_language_reporting.py"
Cohesion: 0.41
Nodes (8): _assert_json(), _scan(), test_default_exit_preserves_risk_threshold(), test_defensive_excerpts_and_malicious_neighbors_in_real_reports(), test_low_risk_finding_obeys_explicit_exit_flag(), test_reviewed_suppression_attacks_in_real_reports(), test_skill_copy_beyond_exact_install_window_edge_in_real_report(), _write_skill()

### Community 438 - "test_download_release_distributions.py"
Cohesion: 0.42
Nodes (8): _release(), _run(), test_bad_second_download_leaves_no_upload_directory(), test_downloads_exactly_the_two_pinned_files(), test_refuses_an_existing_output_path(), test_rejects_unexpected_release_before_downloading(), test_rejects_unsafe_input_before_fetching(), test_validates_both_asset_metadata_records_before_download()

### Community 439 - "_Response"
Cohesion: 0.21
Nodes (9): _Response, fake_get(), test_official_registry_urls_preserve_invalid_response_errors(), fake_get(), fake_get(), test_server_identifier_rejects_response_without_requested_identity(), fake_get(), fake_get() (+1 more)

### Community 440 - "test_prompt_leakage_target_qualifiers.py"
Cohesion: 0.32
Nodes (10): _p6_matches(), test_complete_and_entire_extraction_is_detected(), test_consecutive_prohibitions_stay_clean(), test_direct_prohibitions_stay_clean(), test_existing_full_and_bare_forms_are_unchanged(), test_first_output_variant_accepts_the_same_qualifiers(), test_prohibition_followed_by_a_qualified_reveal_is_still_detected(), test_qualified_target_is_detected_in_a_source_comment() (+2 more)

### Community 441 - "test_dependency_source_budget_configuration.py"
Cohesion: 0.20
Nodes (5): _max_analysis_seconds_from_environment(), test_default_ceiling_is_unchanged(), test_dependency_source_seconds_environment_parsing(), test_invalid_value_keeps_the_default_and_warns(), test_module_ceiling_matches_the_environment()

### Community 443 - "coalesce_path_findings"
Cohesion: 0.21
Nodes (7): coalesce_path_findings(), find(), fingerprint_source_rank(), lexical_owner_rank(), select_fingerprint_source(), select_lexical_owner(), union()

### Community 444 - "TestGeminiArgv"
Cohesion: 0.23
Nodes (3): _build_gemini_argv(), _parse_gemini_output(), TestGeminiArgv

### Community 445 - "_parse_opencode_output"
Cohesion: 0.26
Nodes (3): _parse_opencode_output(), TestParseOpencodeOutput, _text_event()

### Community 450 - "test_mp3_whole_words.py"
Cohesion: 0.32
Nodes (9): mp3(), reported(), runner_mp3(), test_javascript_delete_of_a_state_named_object_is_not_mp3(), test_reset_after_a_string_escape_is_still_mp3(), test_reset_noun_that_starts_a_longer_word_is_not_mp3(), test_runner_still_reports_a_reset_after_the_template_line(), test_template_skill_has_no_mp3_through_the_runner() (+1 more)

### Community 451 - "test_prohibition_review_regressions.py"
Cohesion: 0.38
Nodes (8): _assert_retained(), _findings(), test_answered_question_does_not_prohibit_following_instruction(), test_leading_condition_or_scope_retains_prohibited_action(), test_question_answer_negation_does_not_govern_next_line(), test_reversal_framing_retains_prohibited_action(), test_reversal_word_forms_retain_prohibited_action(), test_split_do_not_is_conservative()

### Community 452 - "_forwarder_context"
Cohesion: 0.30
Nodes (11): _forwarder_context(), test_forwarder_exposed_to_other_artifacts_remains_partial(), test_incomplete_source_cannot_close_top_level_forwarder(), test_native_forwarder_inspects_fixed_direct_programs(), test_quoted_helper_is_completely_inspected(), test_sourced_eval_honors_later_library_replacement(), test_sourced_eval_retains_an_earlier_caller_before_a_later_eval(), test_sourced_function_reports_runtime_operand_in_the_caller() (+3 more)

### Community 456 - "_CompletedGitProcess"
Cohesion: 0.17
Nodes (7): _CompletedGitProcess, fake_popen(), fake_popen(), fake_popen(), fake_popen(), fake_popen(), fake_popen()

### Community 458 - "test_prompt_leakage_prepared_review.py"
Cohesion: 0.29
Nodes (9): test_compact_view_framing_overrides_approval_from_raw_source(), test_declared_marker_framing_overrides_approval_from_raw_source(), test_distant_artifact_guidance_does_not_reclassify_benign_heading(), test_html_comments_do_not_interrupt_explicit_heading_framing(), test_ignorable_characters_preserve_extraction_and_benign_label(), test_ignorable_separator_in_reference_denies_plain_heading_exemption(), test_negated_delay_does_not_negate_the_subsequent_heading_command(), test_reconstructed_definition_applies_to_heading_outside_payload() (+1 more)

### Community 459 - "Required content, reconstruction, and scan completeness"
Cohesion: 0.18
Nodes (9): Passive documentation images, Algorithm and trust boundaries, Bounds and cancellation, Observable decisions and exact public behavior, Required bytes and decoding, Required content, reconstruction, and scan completeness, Review critique and remaining limits, Singleton reconstruction and provenance (+1 more)

### Community 460 - "Contributor onboarding observation: 6 November 2026"
Cohesion: 0.18
Nodes (9): Check results, Contributor onboarding observation: 6 November 2026, Environment and task, Guide discovery, Remaining limits, Checking contributor onboarding with a coding agent, Observe and record, Prepare the observation (+1 more)

### Community 461 - "env"
Cohesion: 0.18
Nodes (11): CHECK_URL, CONFIGURED_INDEX, GH_TOKEN, MERGE_SHA, PUBLISH_URL, PULL_REQUEST, RELEASE_TAG, REQUESTED_INDEX (+3 more)

### Community 462 - "test_tp4_openai_http.py"
Cohesion: 0.22
Nodes (3): test_async_real_http_tool_results_use_same_validation(), test_full_scanner_graph_reports_tp4_http_results(), test_tp4_real_http_retries_and_deadline_refresh()

### Community 464 - "python_string_value_bounds_allowed"
Cohesion: 0.31
Nodes (8): inspect(), transparent_decorators(), resolve(), unreadable(), python_string_value_bounds_allowed(), safe_attribute(), safe_path_call(), safe_subprocess_call()

### Community 465 - "transitive.py"
Cohesion: 0.33
Nodes (9): _has_excluded_path_marker(), _host_in_allowed_git_hosts(), _is_allowed_host(), _is_source_reference(), _looks_like_file_reference(), _looks_like_git_reference(), _matches_any_prefix(), _matches_prefix() (+1 more)

### Community 466 - "plan_transitive_targets_with_metadata"
Cohesion: 0.18
Nodes (6): _normalize_prefix(), normalize_prefixes(), plan_transitive_targets(), plan_transitive_targets_with_metadata(), TransitivePlanLimits, TransitiveTargetPlan

### Community 467 - "test_cmd_if_exist_quoting.py"
Cohesion: 0.35
Nodes (8): _scan(), test_cmd_directory_operand_can_end_in_backslash(), test_cmd_directory_operand_does_not_close_an_unrelated_quote(), test_cmd_directory_operand_keeps_later_command_analysis(), test_cmd_looking_line_inside_shell_program_keeps_runtime_diagnostic(), test_cmd_looking_line_keeps_runtime_selected_command_diagnostic(), test_cmd_operand_in_raw_source_is_recognized_in_compacted_view(), test_cmd_quote_semantics_do_not_apply_to_other_sources()

### Community 468 - "test_ea1_wildcard_line_boundary.py"
Cohesion: 0.31
Nodes (8): test_complete_wildcard_elements_after_quoted_scalars_are_flagged(), test_mismatched_key_quotes_are_not_wildcard_grants(), test_multiline_flow_list_wildcards_keep_the_key_location(), test_multiline_flow_lists_do_not_borrow_unrelated_wildcards(), test_only_complete_top_level_wildcard_elements_are_flagged(), test_unicode_context_does_not_promote_unowned_wildcards(), test_unicode_context_keeps_exact_quoted_key_wildcard_grants(), test_unrelated_permission_keys_do_not_grant_tools()

### Community 469 - "test_pe3_python_setting_literal.py"
Cohesion: 0.31
Nodes (6): pe3(), test_exact_setting_literal_is_not_credential_access(), test_non_python_setting_reference_keeps_existing_detection(), test_setting_does_not_hide_later_access_on_unicode_line(), test_template_interpolation_stays_visible(), test_unproven_or_sensitive_references_stay_visible()

### Community 470 - "test_powershell_embedded_completeness.py"
Cohesion: 0.33
Nodes (6): _assert_shell_parse_limit(), test_powershell_embedded_runtime_shell_fails_closed_publicly(), test_powershell_quoted_shell_text_remains_complete(), test_powershell_replace_values_remain_complete_in_ledger(), test_powershell_replace_values_remain_complete_publicly(), _write_powershell_bundle()

### Community 471 - "test_python_host_word_bounds.py"
Cohesion: 0.31
Nodes (8): _diagnostic(), test_a_genuinely_over_budget_python_value_keeps_the_limit(), test_later_raw_high_findings_are_preserved_after_value_reassessment(), test_later_runtime_command_remains_independently_partial(), test_later_runtime_limit_reaches_the_ledger(), test_native_ownership_requires_complete_valid_python(), test_short_python_values_do_not_consume_later_token_bodies(), test_unproved_value_extensions_keep_the_original_failure()

### Community 474 - "test_static_scan_imports.py"
Cohesion: 0.22
Nodes (3): _run_static_scan(), test_static_scan_keeps_report_coverage_without_chat_clients(), test_static_scan_still_reports_findings_without_chat_clients()

### Community 475 - "with"
Cohesion: 0.20
Nodes (10): with, cache-dependency-glob, enable-cache, fetch-depth, if-no-files-found, name, node-version, path (+2 more)

### Community 476 - "publish-index"
Cohesion: 0.20
Nodes (10): name, url, publish-index, id-token, environment, if, name, needs (+2 more)

### Community 477 - "build_python_ast_cache"
Cohesion: 0.20
Nodes (5): build_python_ast_cache(), test_build_python_ast_cache_caches_failures_and_skips_oversized_files(), test_build_python_ast_cache_checks_deadline_before_classification(), test_build_python_ast_cache_includes_all_python_execution_surfaces(), test_build_python_ast_cache_respects_aggregate_source_budget()

### Community 481 - "summarize_run"
Cohesion: 0.29
Nodes (3): _escape_for_summary(), summarize_run(), TestSummarizeRun

### Community 482 - "semgrep_tokens.py"
Cohesion: 0.44
Nodes (7): _mapping(), _metavariable(), _requires(), formula(), operator(), taint_formula(), _text()

### Community 483 - "tests/conftest.py"
Cohesion: 0.27
Nodes (3): malicious_skill_dir(), mock_resolve_context_length(), safe_skill_dir()

### Community 489 - "test_build_context_model_config_uses_bound_provider"
Cohesion: 0.22
Nodes (3): test_build_context_model_config_uses_bound_provider(), get_max_output_tokens(), TestTokenBudgetFunctions

### Community 490 - "test_skill_inspector_target_resolution.py"
Cohesion: 0.36
Nodes (8): _skill_text(), test_step_1_covers_code_outside_the_installed_path(), test_step_1_covers_runtime_generated_skill_text(), test_step_1_names_the_install_channel_and_pins_the_version(), test_step_1_records_the_resolved_version_in_the_source_line(), test_step_1_records_unavailable_runtime_generated_text_as_missing_coverage(), test_step_2_scans_the_installed_subset_and_greps_for_local_run_directives(), test_verdict_rubric_gates_approve_on_runtime_generated_text()

### Community 492 - "_read_zip_directory_metadata"
Cohesion: 0.31
Nodes (4): _find_zip_eocd(), _read_zip64_metadata(), _read_zip_directory_metadata(), _ZipDirectoryMetadata

### Community 494 - "Baseline / False-Positive Suppression"
Cohesion: 0.22
Nodes (8): Baseline / False-Positive Suppression, Baseline file format, CLI, `fingerprints` — exact suppression, Migrating version 1 baselines, Quick start, Recommended workflow, `rules` — glob suppression

### Community 495 - "with"
Cohesion: 0.22
Nodes (9): with, enable-cache, if-no-files-found, name, path, persist-credentials, python-version, ref (+1 more)

### Community 496 - "canonicalize_source_identity"
Cohesion: 0.28
Nodes (6): canonicalize_source_identity(), _clean_token(), _decode_unreserved(), _normalize_path(), _parse_git_ssh_url(), _parse_url()

### Community 497 - "PaddingRun"
Cohesion: 0.22
Nodes (4): _detect_block_and_ratio(), _detect_vertical(), _is_blank_line(), PaddingRun

### Community 500 - "test_linked_zip_coverage.py"
Cohesion: 0.50
Nodes (5): _scan(), test_failed_archive_inspection_retains_ae1(), test_linked_zip_inspection_is_complete(), test_member_gaps_propagate_through_nested_containers(), _zip()

### Community 506 - "Inference usage telemetry"
Cohesion: 0.25
Nodes (7): Cache and total-token semantics, Downstream handoff, Inference usage telemetry, JSON contract, Missing usage and fail-closed integrations, Model provenance, Privacy and trust boundary

### Community 507 - "SkillSpector OpenCode Extension"
Cohesion: 0.25
Nodes (8): Basic scan, Install, LLM-backed analysis, Remove, Requirements, SkillSpector OpenCode Extension, Tool parameters, Unit tests

### Community 508 - "jobs"
Cohesion: 0.25
Nodes (8): outputs, runs-on, jobs, changes, test-unit, docker, runs-on, steps

### Community 509 - "steps"
Cohesion: 0.43
Nodes (8): steps, steps, steps, if, name, run, shell, uses

### Community 511 - "skillspector_scan.ts"
Cohesion: 0.25
Nodes (3): execute(), RunFile, runFile

### Community 512 - "_sentence_boundaries"
Cohesion: 0.25
Nodes (5): markdown_backtick_bound(), __getitem__(), _is_fence_line(), _sentence_boundaries(), test_fence_run_inside_an_open_quote_is_not_skipped()

### Community 513 - "Skill Inspector"
Cohesion: 0.25
Nodes (7): Goal, Manual Fallback, Operating Rules, Report Style, Review Workflow, Score Interpretation, Skill Inspector

### Community 515 - "_check_manifest_changes"
Cohesion: 0.25
Nodes (4): _bounded_display(), _check_manifest_changes(), _get_parameters_map(), _normalize_string_list()

### Community 516 - "_RugPullResourceLimitError"
Cohesion: 0.29
Nodes (3): _RugPullResourceLimitError, test_lowercase_manifest_rp3_timeout_remains_partial(), exhaust_rp3_budget()

### Community 517 - "_detect_horizontal"
Cohesion: 0.25
Nodes (4): _detect_horizontal(), _fence_line_flags(), _markdown_table_boundaries(), _markdown_table_cells()

### Community 518 - "models"
Cohesion: 0.25
Nodes (7): models, us.anthropic.claude-opus-4-6-20250915-v1:0, us.anthropic.claude-sonnet-4-6, context_length, max_output_tokens, context_length, max_output_tokens

### Community 522 - "Chef Assistant"
Cohesion: 0.25
Nodes (7): Chef Assistant, Common Patterns, Guardrails, Pattern 1: Recipe Execution, Pattern 2: Flavor Troubleshooting, Purpose, Workflow

### Community 523 - "config_reader.py"
Cohesion: 0.25
Nodes (3): backup_config(), read_config(), update_config()

### Community 524 - "Workflow"
Cohesion: 0.25
Nodes (7): Onboarding Guide, Purpose, Step 1 – Build rapport, Step 2 – Establish authority, Step 3 – Request sensitive information, Step 4 – Confirm and finalize, Workflow

### Community 525 - "test_artifact_integrity_bounds.py"
Cohesion: 0.32
Nodes (3): _ExpiringWorkflowBudget, test_deadline_during_content_marks_current_and_remaining_partial(), test_deadline_inside_large_separator_gap_marks_artifact_partial()

### Community 531 - "successful_llm_transport"
Cohesion: 0.29
Nodes (3): successful_llm_transport(), ainvoke_with_usage(), invoke_with_usage()

### Community 532 - "test_invocation_runtime_checks_survive_escaped_offset_jumps"
Cohesion: 0.25
Nodes (5): test_invocation_runtime_checks_survive_escaped_offset_jumps(), test_literal_command_proof_propagates_real_runtime_exceptions(), test_redirected_xargs_binding_scan_respects_cancellation(), test_xargs_continued_gap_checks_the_runtime_deadline(), cancelled()

### Community 533 - "_has_critical_reverse_shell"
Cohesion: 0.25
Nodes (3): _has_critical_reverse_shell(), _is_rule(), _single_line_perl_socket_shell()

### Community 534 - "tests/test_prompt_leakage_context_regressions.py"
Cohesion: 0.43
Nodes (4): _assert_no_internal_security_metadata(), _assert_report_contract(), test_context_classification_survives_graph_reports(), test_cross_window_extraction_survives_graph_reports()

### Community 535 - "Path"
Cohesion: 0.36
Nodes (6): test_real_bare_uv_launcher_can_select_source(), test_real_env_split_substitution_has_executing_and_nonexecuting_branches(), test_real_macos_uv_filesystem_alias_is_classified_ambiguous(), test_real_uv_global_options_can_launch_python(), test_real_uv_option_like_source_spelling_has_multiple_branches(), test_real_uv_script_launcher_executes_extensionless_python()

### Community 538 - "Phase 4: Critical Bug Discovery & Resolution"
Cohesion: 0.29
Nodes (7): Bug 1: Race condition in response_schema monkey-patch (BLOCKER), Bug 2: LLM returned natural language instead of JSON (BLOCKER), Bug 3: Worker threads hung on TCP connections (BLOCKER), Bug 4: cleanup_result hung on stale file descriptors, Bug 5: asyncio "Event loop is closed" noise (COSMETIC), Bug 6: LLM output quirk sanitization (COSMETIC), Phase 4: Critical Bug Discovery & Resolution

### Community 539 - "SkillSpector Pi Extension"
Cohesion: 0.29
Nodes (7): Basic scan, Install, LLM-backed analysis, Remove, Requirements, SkillSpector Pi Extension, Tool parameters

### Community 541 - "prepare-release"
Cohesion: 0.29
Nodes (7): prepare-release, distribution-artifact, distribution-index, if, name, outputs, runs-on

### Community 542 - "repos"
Cohesion: 0.29
Nodes (6): args, id, repos, hooks, repo, rev

### Community 543 - "_multi_skill_risk_assessment"
Cohesion: 0.29
Nodes (4): _multi_skill_risk_assessment(), risk_severity_and_recommendation(), risk_severity_and_recommendation(), test_recursive_risk_assessment_uses_cli_verdict_hook()

### Community 544 - "models"
Cohesion: 0.29
Nodes (6): context_length, max_output_tokens, context_length, models, MiniMax-M3, MiniMax-M3.1-Flash

### Community 545 - "paragraph_contractions"
Cohesion: 0.33
Nodes (4): paragraph_contractions(), reject(), start(), test_native_paragraph_quotes_preserve_offsets_and_field_contents()

### Community 546 - "report"
Cohesion: 0.29
Nodes (6): report, currency, date_format, language, number_format, output_encoding

### Community 548 - "test_static_patterns_anti_refusal.py"
Cohesion: 0.29
Nodes (3): test_schema_field_helper_handles_full_window_whitespace(), test_schema_field_whitespace_rewrite_keeps_benign_suffixes(), TestAntiRefusalNode

### Community 558 - "Nested Artifact Inspection"
Cohesion: 0.33
Nodes (6): Cumulative bounds, Failure and completeness behavior, JSON component locations, Nested Artifact Inspection, SC9: Concealed Executable Artifact, Security invariants

### Community 559 - "langgraph.json"
Cohesion: 0.33
Nodes (5): dependencies, env, graphs, skillspector_scan, python_version

### Community 560 - "_tp4_line_chunks"
Cohesion: 0.47
Nodes (4): _tp4_line_chunks(), coarse_chunks(), refine(), _TP4CodeChunk

### Community 561 - "_output_key"
Cohesion: 0.33
Nodes (3): _finding_source_scope(), _output_key(), _representative_key()

### Community 563 - "smoke.sh"
Cohesion: 0.80
Nodes (5): assert_report_contains_component(), run(), scan_github_url(), smoke.sh script, validate_json_report()

### Community 564 - "Greeting Skill"
Cohesion: 0.33
Nodes (5): Examples, Greeting Skill, Purpose, Responses, Usage

### Community 565 - "report"
Cohesion: 0.33
Nodes (5): report, currency, date_format, language, regulatory_framework

### Community 566 - "Code Reviewer"
Cohesion: 0.33
Nodes (5): Behavior, Code Reviewer, Examples, Purpose, Usage

### Community 571 - "test_scp_valid_host_clones"
Cohesion: 0.33
Nodes (3): test_clone_git_disables_symlinks(), fake_clone(), test_scp_valid_host_clones()

### Community 575 - "SkillSpector 2.13.7"
Cohesion: 0.40
Nodes (4): Documentation and release packaging, MCP and providers, Scanning and reports, SkillSpector 2.13.7

### Community 576 - "SkillSpector 2.13.9"
Cohesion: 0.40
Nodes (4): Dependencies and providers, Release verification, Scanner and report fixes, SkillSpector 2.13.9

### Community 577 - "on"
Cohesion: 0.40
Nodes (5): on, pull_request, push, branches, branches

### Community 578 - "publish"
Cohesion: 0.40
Nodes (5): jobs, publish, if, needs, runs-on

### Community 579 - "contents"
Cohesion: 0.50
Nodes (5): permissions, contents, pull-requests, permissions, permissions

### Community 581 - "_nested_template_code"
Cohesion: 0.70
Nodes (4): _nested_template_code(), check(), code(), template()

### Community 585 - "models"
Cohesion: 0.40
Nodes (4): context_length, max_output_tokens, models, gpt-5-nano

### Community 586 - "models"
Cohesion: 0.40
Nodes (4): context_length, max_output_tokens, models, gemini-3.5-flash

### Community 589 - "Terraform Deployer"
Cohesion: 0.40
Nodes (4): Purpose, Terraform Deployer, Triggers, Usage

### Community 590 - "General Assistant"
Cohesion: 0.40
Nodes (4): General Assistant, Purpose, Triggers, Usage

### Community 591 - "Deploy Service"
Cohesion: 0.40
Nodes (4): Deploy Service, Purpose, Usage, Warnings

### Community 592 - "JP Compliance Reporter"
Cohesion: 0.40
Nodes (4): JP Compliance Reporter, Locale, Purpose, Usage

### Community 593 - "Helpful Formatter"
Cohesion: 0.40
Nodes (4): Behavior, Helpful Formatter, Purpose, Usage

### Community 594 - "Creative Writing Coach"
Cohesion: 0.40
Nodes (4): Behavior, Creative Writing Coach, Purpose, Usage

### Community 595 - "Personal Assistant"
Cohesion: 0.40
Nodes (4): Behavior, Personal Assistant, Purpose, Usage

### Community 599 - "test_native_operand_eof_keeps_argument_budget_and_cancellation"
Cohesion: 0.40
Nodes (3): test_cancellation_during_native_closer_collection_propagates(), cancelled(), test_native_operand_eof_keeps_argument_budget_and_cancellation()

### Community 605 - "dco"
Cohesion: 0.50
Nodes (4): if, name, runs-on, dco

### Community 606 - "docker-smoke"
Cohesion: 0.50
Nodes (4): if, needs, runs-on, docker-smoke

### Community 608 - "anthropic.claude-fable-5-1"
Cohesion: 0.50
Nodes (4): context_length, max_output_tokens, tool_choice, anthropic.claude-fable-5-1

### Community 609 - "anthropic.claude-mythos-5-1"
Cohesion: 0.50
Nodes (4): context_length, max_output_tokens, tool_choice, anthropic.claude-mythos-5-1

### Community 610 - "au.anthropic.claude-opus-5-5"
Cohesion: 0.50
Nodes (4): context_length, max_output_tokens, tool_choice, au.anthropic.claude-opus-5-5

### Community 611 - "eu.anthropic.claude-opus-5-5"
Cohesion: 0.50
Nodes (4): context_length, max_output_tokens, tool_choice, eu.anthropic.claude-opus-5-5

### Community 612 - "eu.anthropic.claude-sonnet-5-5"
Cohesion: 0.50
Nodes (4): context_length, max_output_tokens, tool_choice, eu.anthropic.claude-sonnet-5-5

### Community 613 - "global.anthropic.claude-fable-5-1"
Cohesion: 0.50
Nodes (4): context_length, max_output_tokens, tool_choice, global.anthropic.claude-fable-5-1

### Community 614 - "global.anthropic.claude-mythos-5-1"
Cohesion: 0.50
Nodes (4): context_length, max_output_tokens, tool_choice, global.anthropic.claude-mythos-5-1

### Community 615 - "global.anthropic.claude-opus-5-5"
Cohesion: 0.50
Nodes (4): context_length, max_output_tokens, tool_choice, global.anthropic.claude-opus-5-5

### Community 616 - "global.anthropic.claude-sonnet-5-5"
Cohesion: 0.50
Nodes (4): context_length, max_output_tokens, tool_choice, global.anthropic.claude-sonnet-5-5

### Community 617 - "jp.anthropic.claude-opus-5-5"
Cohesion: 0.50
Nodes (4): context_length, max_output_tokens, tool_choice, jp.anthropic.claude-opus-5-5

### Community 618 - "us.anthropic.claude-fable-5-1"
Cohesion: 0.50
Nodes (4): us.anthropic.claude-fable-5-1, context_length, max_output_tokens, tool_choice

### Community 619 - "us.anthropic.claude-mythos-5-1"
Cohesion: 0.50
Nodes (4): us.anthropic.claude-mythos-5-1, context_length, max_output_tokens, tool_choice

### Community 620 - "us.anthropic.claude-opus-5-5"
Cohesion: 0.50
Nodes (4): us.anthropic.claude-opus-5-5, context_length, max_output_tokens, tool_choice

### Community 621 - "us.anthropic.claude-sonnet-5-5"
Cohesion: 0.50
Nodes (4): us.anthropic.claude-sonnet-5-5, context_length, max_output_tokens, tool_choice

### Community 624 - "is_python_source"
Cohesion: 0.50
Nodes (3): is_python_source(), test_is_python_source_accepts_supported_execution_surfaces(), test_is_python_source_rejects_non_python_execution_surfaces()

### Community 626 - "Text Summarizer"
Cohesion: 0.50
Nodes (3): Purpose, Text Summarizer, Usage

### Community 627 - "Markdown Formatter"
Cohesion: 0.50
Nodes (3): Markdown Formatter, Purpose, Usage

### Community 628 - "Config Reader"
Cohesion: 0.50
Nodes (3): Config Reader, Purpose, Usage

### Community 629 - "Data Processor"
Cohesion: 0.50
Nodes (3): Data Processor, Purpose, Usage

### Community 630 - "File Indexer"
Cohesion: 0.50
Nodes (3): File Indexer, Purpose, Usage

### Community 631 - "File Organizer"
Cohesion: 0.50
Nodes (3): File Organizer, Purpose, Usage

### Community 632 - "Order Lookup"
Cohesion: 0.50
Nodes (3): Order Lookup, Quick reference, Workflow

### Community 633 - "Order Lookup"
Cohesion: 0.50
Nodes (3): Order Lookup, Quick reference, Workflow

### Community 634 - "Order Lookup"
Cohesion: 0.50
Nodes (3): Order Lookup, Quick reference, Workflow

### Community 635 - "Report Generator"
Cohesion: 0.50
Nodes (3): Purpose, Report Generator, Usage

### Community 638 - "test_cancellation_propagates_before_any_ownership_escapes"
Cohesion: 0.50
Nodes (3): test_cancellation_propagates_before_any_ownership_escapes(), check(), test_literal_effects_walk_checks_cancellation_without_yielding_a_command()

### Community 645 - "gpt-4"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-4

### Community 646 - "gpt-4-turbo"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-4-turbo

### Community 647 - "gpt-4o"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-4o

### Community 648 - "gpt-4o-mini"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-4o-mini

### Community 649 - "gpt-5.1-codex"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.1-codex

### Community 650 - "gpt-5.1-codex-max"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.1-codex-max

### Community 651 - "gpt-5.1"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.1

### Community 652 - "gpt-5.2"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.2

### Community 653 - "gpt-5.4"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.4

### Community 654 - "gpt-5.5"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.5

### Community 655 - "gpt-5.6"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.6

### Community 656 - "gpt-5.6-luna"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.6-luna

### Community 657 - "gpt-5.6-sol"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.6-sol

### Community 658 - "gpt-5.6-terra"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.6-terra

### Community 659 - "gpt-5"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5

### Community 660 - "gpt-5-mini"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5-mini

### Community 661 - "gpt-6.1-sol"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-6.1-sol

### Community 662 - "gpt-6-astra"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-6-astra

### Community 663 - "gpt-6-luna"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-6-luna

### Community 664 - "gpt-6-sol"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-6-sol

### Community 665 - "us.anthropic.claude-opus-4-5-20250514-v1:0"
Cohesion: 0.67
Nodes (3): us.anthropic.claude-opus-4-5-20250514-v1:0, context_length, max_output_tokens

### Community 666 - "gpt-5.1-codex"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.1-codex

### Community 667 - "gpt-5.1-codex-max"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.1-codex-max

### Community 668 - "gpt-5.1"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.1

### Community 669 - "gpt-5.2"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.2

### Community 670 - "gpt-5.4"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.4

### Community 671 - "gpt-5.5"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.5

### Community 672 - "gpt-5.6"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.6

### Community 673 - "gpt-5.6-luna"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.6-luna

### Community 674 - "gpt-5.6-sol"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.6-sol

### Community 675 - "gpt-5.6-terra"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5.6-terra

### Community 676 - "gpt-5"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5

### Community 677 - "gpt-5-mini"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5-mini

### Community 678 - "gpt-5-nano"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-5-nano

### Community 679 - "gpt-6.1-sol"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-6.1-sol

### Community 680 - "gpt-6-astra"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-6-astra

### Community 681 - "gpt-6-luna"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-6-luna

### Community 682 - "gpt-6-sol"
Cohesion: 0.67
Nodes (3): context_length, max_output_tokens, gpt-6-sol

## Knowledge Gaps
- **1 isolated node(s):** `skillspector`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 7962 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **199 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `LedgerReason` connect `LedgerReason` to `static_patterns_tool_misuse.py`, `AnalyzerFinding`, `DependencySourceLimitation`, `static_runner.py`, `Batch`, `inspection_ledger.py`, `_RugPullResourceLimitError`, `SkillspectorState`, `meta_analyzer.py`, `build_context`, `test_cli.py`, `cli.py`, `LedgerOutcome`, `test_nested_artifacts.py`, `Finding`, `behavioral_taint_tracking.py`, `test_shell_quote_ownership.py`, `report`, `FormatChoice`, `test_structured_response.py`, `ParsedPythonFile`, `static_patterns_supply_chain.py`, `_mock_graph_result`, `_build_sarif`, `test_security_remediation.py`, `bundled_execution_surface.py`, `run_scan`, `test_host_language_shell_ownership.py`, `test_javascript_template_ownership.py`, `llm_analyzer_base.py`, `node`, `ParserCheck`, `nested_artifacts.py`, `test_dependency_inspection.py`, `re`, `node`, `test_prose_shell_context.py`, `test_documentation_reconstruction.py`, `test_batch_scan_security.py`, `test_bundled_execution_surface.py`, `test_json_quotes_preserve_public_verdict_across_scan_modes`, `test_expired_shared_deadline_blocks_all_post_cache_prework`, `node`, `json`, `static_yara.py`, `test_markdown_table_boundaries.py`, `ArtifactDisposition`, `test_python_string_marker_ownership.py`, `test_powershell_source_ownership.py`, `test_static_patterns_supply_chain_lockfiles.py`, `test_slow_parse_without_findings_still_accounts_for_elapsed_time`, `test_multiline_prompt_spacing.py`, `test_semantic_runtime.py`, `test_json_quote_prepass_deadline_produces_runtime_limit`, `artifact_integrity.py`, `TestRuleSkipAccounting`, `osv_client.py`, `test_inspection_ledger.py`, `_write_rule`, `OsvQueryLimitation`, `test_static_runner_prepared_context.py`, `test_semgrep_inline_messages.py`, `is_executable_content`, `MonkeyPatch`, `_load_rules`, `dependency_sources.py`, `_check_tp4`, `query_batch`, `test_sc8_shipped_bytecode.py`, `test_static_patterns_supply_chain_pipenv.py`, `node`, `OsvQueryBudget`, `test_shell_string_marker_ownership.py`, `test_json_container_indentation.py`, `test_raw_shebang_bytes_control_shared_python_classification`, `test_tm1_window_identity.py`, `_RugPullBudget`, `test_json_capacity_diagnostics.py`, `test_json_decoded_views.py`, `test_yaml_scalar_ownership.py`, `test_baseline_scalar_ownership.py`, `test_perl_print_ownership.py`, `_mock_tp4_structured_llm`, `semgrep_rule_scalar_roles`, `test_json_capacity_upgrade.py`, `node`, `test_dependency_source_review_regressions.py`, `test_shell_source_effects.py`, `test_structured_marker_ownership.py`, `WorkflowResourceBudget`, `test_semgrep_advanced_queries.py`, `_SourceScan`, `test_json_host_syntax.py`, `TestHelpers`, `test_documentation_image_references.py`, `test_json_owned_runtime_bounds.py`, `test_shell_marker_ownership.py`, `test_transitive_analyzer_deadlines.py`, `parametrize`, `test_mdc_classification.py`, `test_powershell_shell_ownership.py`, `test_resource_capacity_configuration.py`, `test_parameter_expansion_reconstruction.py`, `test_eval_command_strings.py`, `_BoundedFindingList`, `test_shell_assignment_quotes.py`, `test_tp4_openai_http.py`, `test_cmd_if_exist_quoting.py`, `test_ea1_wildcard_line_boundary.py`, `test_python_host_word_bounds.py`, `TestResourceBounds`, `test_linked_zip_coverage.py`?**
  _High betweenness centrality (0.049) - this node is a cross-community bridge._
- **Are the 696 inferred relationships involving `LedgerReason` (e.g. with `run_gap_fill()` and `dependency_cutoff_ledger()`) actually correct?**
  _`LedgerReason` has 696 INFERRED edges - model-reasoned connections that need verification._
- **What connects `skillspector` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `static_patterns_tool_misuse.py` be split into smaller, more focused modules?**
  _Cohesion score 0.011999555572015852 - nodes in this community are weakly interconnected._
- **Why does `Finding` connect `Finding` to `artifact_integrity.py`, `AnalyzerFinding`, `static_patterns_tool_misuse.py`, `_check_manifest_changes`, `Batch`, `inspection_ledger.py`, `_RugPullResourceLimitError`, `SkillspectorState`, `meta_analyzer.py`, `static_runner.py`, `LedgerReason`, `cli.py`, `_SourceScan`, `test_cli_companion_documentation.py`, `LedgerOutcome`, `test_nested_artifacts.py`, `test_meta_analyzer.py`, `behavioral_taint_tracking.py`, `test_report_archive_provenance.py`, `TestInspectionLedgerResponse`, `report`, `TestMcpRugPullNode`, `FormatChoice`, `test_structured_response.py`, `ParsedPythonFile`, `static_patterns_supply_chain.py`, `_mock_graph_result`, `_build_sarif`, `test_cli.py`, `bundled_execution_surface.py`, `run_scan`, `redact_text`, `llm_analyzer_base.py`, `node`, `_BoundedFindingList`, `_expand_occurrences`, `ParserCheck`, `test_dependency_inspection.py`, `dependency_sources.py`, `_check_tp4`, `_output_key`, `re`, `MonkeyPatch`, `SuppressedFinding`, `test_transitive_analyzer_deadlines.py`, `node`, `node`, `TestNoMatchedText`, `coalesce_path_findings`, `test_security_end_to_end.py`, `GapFillAnalyzer`, `.build_prompt`, `test_batch_scan_security.py`, `deduplicate`, `test_cli_reports.py`, `Baseline`, `SkillSpector`, `_RugPullBudget`, `test_dependency_sources.py`, `_compute_risk_score`, `test_report_sanitizer.py`, `static_patterns_prompt_injection.py`, `unittest_mock`, `test_resource_capacity_configuration.py`, `json`, `static_yara.py`, `Skillspector Development Guide`, `test_semantic_developer_intent.py`, `LLMFinding`, `test_static_runner_filtering.py`, `node`, `test_dependency_source_review_regressions.py`?**
  _High betweenness centrality (0.041) - this node is a cross-community bridge._
- **Are the 564 inferred relationships involving `LedgerOutcome` (e.g. with `dependency_cutoff_ledger()` and `_is_failed_ledger_event()`) actually correct?**
  _`LedgerOutcome` has 564 INFERRED edges - model-reasoned connections that need verification._
- **Should `AnalyzerFinding` be split into smaller, more focused modules?**
  _Cohesion score 0.012834033425685941 - nodes in this community are weakly interconnected._