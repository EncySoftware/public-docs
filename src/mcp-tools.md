# Agent tools

The agent works through tools. You normally do not call them yourself: the agent picks the right
tool for a request. The catalog below tells you what the assistant is capable of.

Tools that only read run at once; a tool that changes the project, files or the machine shows an
approval card in the chat. The tools come in groups — the CAM tools, the knowledge tools, the
cutting tool catalog, the cloud projects, the robot programming system — and an approval card can
allow a single tool or its whole group.

Which groups are available depends on the program the window works with (see [Programs](programs.md)):

- **CAM system** — all the groups except the robot programming system.
- **Robot programming system** — the knowledge, catalog and cloud tools and the tools of the
  robot programming system.
- **Tuner** or **no program** — the knowledge, catalog and cloud tools.

Some CAM tools need a newer version of the CAM system — see
[Requirements](getting-started.md#requirements). With **Don't take screenshots** on,
`cam_screenshot` is not available.

## CAM tools

| Category | Tools |
|----------|-------|
| **Project & calculation** | cam_info, cam_status, cam_new_project, cam_open_project, cam_save_project, cam_calculate, cam_reset_calculate, cam_simulate |
| **Composite pipelines** | cam_open_and_calculate, cam_calculate_and_save, cam_run_pipeline, cam_scan_project |
| **Operations** | cam_create_operation, cam_move_operation, cam_delete_operation, cam_select_operation, cam_set_params, cam_get_params, cam_set_safe_level, cam_list_operation_types, cam_reset_toolpath, cam_reset_simulation, cam_load_nc_program |
| **Geometry** | cam_import_geometry, cam_list_geometry, cam_assign_geometry, cam_export_selected_to_step, cam_add_hole, cam_add_group, cam_list_job_items, cam_set_job_item, cam_model_tree |
| **Sketcher** | cam_add_point, cam_add_line, cam_add_normal_line, cam_add_polyline, cam_add_spline |
| **Tools** | cam_list_tools, cam_list_library_tools, cam_add_tool, cam_assign_tool, cam_get_tool_properties, cam_set_tool_properties |
| **Tool assembly & machine kit** | cam_tool_assembly_state, cam_tool_assembly_command, cam_equipment_state, cam_equipment_command, cam_install_tool_kit, cam_machine_readiness, cam_set_tools_mode, cam_mounting_connections, cam_set_mounting_connection |
| **Machine** | cam_set_machine, cam_list_machine_connectors, cam_setup_workpiece, cam_get_machine_config, cam_set_machine_config, cam_get_approach_return, cam_set_approach_return, cam_set_tool_connector, cam_add_fixture, cam_set_cs |
| **Setup planning** | cam_machine_kinematics, cam_machine_reach, cam_body_features, cam_plan_vise_setup, cam_plan_index_setup |
| **Setup building** | cam_create_setup, cam_create_stock, cam_add_vise, cam_apply_vise_setup, cam_set_work_offset, cam_transform_part |
| **Kinematics** | cam_compute_workpiece_matrix |
| **NC code & saving** | cam_generate_nc, cam_build_postprocessor, cam_save_cldata, cam_save_machining_result |
| **Simulation** | cam_set_simulation_method, cam_get_simulation_method, cam_simulation_goto_error, cam_simulation_get_current_frame, cam_simulation_read_frames, cam_simulate_to_current_frame, cam_get_tool_position |
| **Nesting** | cam_run_nesting, cam_get_nesting_info, cam_nesting_cancel, cam_nesting_open, cam_nesting_run, cam_nesting_save, cam_nesting_close, cam_nesting_state, cam_nesting_command |
| **Extensions** | cam_extension_start, cam_extension_build, cam_extension_run, cam_extension_set_type, cam_extension_api |
| **Macros** | cam_list_macros, cam_macro_schema, cam_create_macro, cam_run_macro, cam_delete_macro |
| **Macro recording** | cam_macro_record_start, cam_macro_record_capture, cam_macro_record_add_step, cam_macro_record_add_recognize_feature, cam_macro_record_status, cam_macro_record_save, cam_macro_record_discard |
| **View** | cam_rotate_view, cam_zoom_all, cam_zoom_to_point, cam_set_work_mode, cam_screenshot, cam_get_visibility, cam_set_visibility |
| **Utilities** | cam_list_utilities, cam_run_utility |
| **Feeds, speeds & time** | cam_list_feeds_speeds, cam_query_feeds_speeds, cam_calculate_mrr_toollife, cam_estimate_cycle_time, cam_collect_operation_times |
| **Feature recognition in the project** | cam_find_features, cam_select_entities, cam_detect_features |
| **Feature recognition in a STEP file** | cam_brep_classify, cam_smart_override_segment, cam_segment_step, cam_aagnet_segment, cam_cadnet_segment |
| **STL analysis** — mesh metrics, a machining result against the target model | cam_analyze_stl, cam_compare_result |
| **CAM system data** — machine schemas, tool libraries, feeds and speeds databases, postprocessor templates, sample models | cam_list_system_data, cam_list_supplement |
| **Export, logs & notifications** | cam_export_info, cam_collect_logs, cam_get_notifications |

## Knowledge

These tools work without the CAM system.

| Category | Tools |
|----------|-------|
| **Documentation** | cam_search_docs, cam_search_docs_semantic, cam_read_doc |
| **Machine manuals** | cam_search_machine_manual |
| **Operation parameters** | cam_list_params, cam_find_param, cam_list_operation_types |
| **AI skills** | skill_list, skill_get, user_skill_add, user_skill_import, user_skill_list, user_skill_delete |

## Cutting tool catalog

Finding the tools of a setup sheet in the cutting tool catalog, assembling them and saving tool
kits — see [Setup sheets, tools and setups](setup-and-tools.md).

| Category | Tools |
|----------|-------|
| **Catalog** | catalog_sources, catalog_find, catalog_describe, catalog_match_rows |
| **Assembly & kits** | catalog_assemble, catalog_build_kit, catalog_save_library |

## Cloud projects

Reading the team's cloud projects. Read only.

| Tools |
|-------|
| cloud_list_projects, cloud_get_project, cloud_list_operations, cloud_list_operation_groups, cloud_list_tools, cloud_get_preview_status, cloud_list_members |

## Robot programming system

The tools of the robot programming system's own API, available when the window works with that
program: `methods` lists the methods of its API, `method` describes one, `call` runs it. A call
that moves a real robot always asks for approval.
