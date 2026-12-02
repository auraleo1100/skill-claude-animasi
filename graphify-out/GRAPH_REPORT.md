# Graph Report - skills-copy  (2026-12-02)

## Corpus Check
- 106 files · ~149,779 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 2 file(s) not represented in the graph (top: (none) 2)

## Summary
- 1438 nodes · 3018 edges · 110 communities (104 shown, 6 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 253 edges (avg confidence: 0.84)
- Token cost: 4,230,000 input · 0 output

## Community Hubs (Navigation)
- Bridge Shot Camera Plan
- Town Geometry Builder
- Cast FX and Soldiers
- Synth Instruments
- Look-Match Reports to Code
- Audio Mixdown
- Procedural SFX Generator
- Painted Texture Generators
- World Scene and Lights
- Character Body Drawing
- SFX Cue Rendering
- Toon Character Toolkit
- Outlines and Texture Reports
- Face and Pen Primitives
- World Actors and Fx
- Crowd and Park Props
- Graphify Update and Hooks
- Sound Timeline Events
- Bridge Remotion Composition
- Colour Grade Shader
- Graphify Query and MCP
- Bridge Collapse Physics
- Ink and DOF Post Pipeline
- March Music Arranger
- Short 02 Horse-Race Bet
- Card Shading Materials
- Graphify Skill Core
- Short 12 Cannon Ammo
- Synth Voice Crowd
- Graphify Extraction Spec
- DSP Filters
- Post FX Setup
- Graphify Detect and Transcribe
- Cartoon Pipeline Overview
- Short 13 Knight Pardons
- Short 18 Time Slowing
- Short 03 Town Button
- Short 09 Japanese Firing Room
- Short 14 Spear vs Shield
- Short 20 Edison Nap Trick
- Trees and Vegetation
- Ink and Lens Blur Modules
- Graphify Build and Report
- Grade Report and Look Targets
- Short 01 Ship Cook Storm
- Short 05 Memory Shop
- Short 06 Vault Buster Lottery
- Short 08 Lottery Clerk
- Short 10 Creeping Couch
- Short 17 Slot Near-Miss
- Lens Blur Effect Class
- Graphify Semantic Extraction
- Bridge Short README and Script
- Frame 20a Nerve Signal
- Cartoon Short Skill Workflow
- Motion Report Camera Grammar
- Short 07 Safety Coffin
- Short 11 Dragon Seismoscope
- Short 19 Benford's Law
- Still Render Script
- Graphify GitHub and Merge
- Story Camera Easing
- Frame 01b Pirate Climb
- Frame 02b Betting Parlor
- Bridge Soundtrack Cues
- Short 04 Quick-Draw
- Graphify Extra Exports
- Graphify AST Extraction
- Frame 02a Spyglass
- Frame 03b Red Button
- Frame 04b Saloon Poker
- Frame 08b Winners Wall
- Frame 11b Night Village
- Frame 12a Shot Crate
- Frame 12b Carcass Crate
- Frame 13b Pardon Document
- Frame 16a Pachinko Police
- Frame 17a Slot Feeding
- Frame 18a Support Group
- Frame 19a Hotel Floors
- Frame 19b Office Cheques
- Short 15 Painkillers
- Reference Style Bible
- Frame 01a Ship Deck
- Frame 04a Cowboy Sheriff
- Frame 05b Bedtime Memory
- Frame 07a Graveyard Bell
- Frame 07b Coffin Parlor
- Frame 08a Cashier Iris
- Frame 09b Night Office
- Frame 10a Kitchen
- Frame 10b Night Watch
- Frame 11a Dragon Frog
- Frame 13a Pardons Stall
- Frame 14a Two Armies
- Frame 14b Blacksmith Forge
- Frame 15a Brain Not Included
- Frame 16b Prize Hall
- Frame 18b Flip-Book
- Frame 20b Magnet Car
- Short 16 Pachinko Loophole
- Frame 03a Ladder Climb
- Frame 05a Rainy Bike Fall
- Frame 06a Ticket Match-3
- Frame 06b Number Grid
- Frame 09a Office Slacker
- Film Grain Effect
- Cloud Palettes
- Sky Gradients

## God Nodes (most connected - your core abstractions)
1. `ns()` - 64 edges
2. `ctex()` - 34 edges
3. `fades()` - 33 edges
4. `pushK()` - 33 edges
5. `bodyFront()` - 32 edges
6. `cues()` - 30 edges
7. `bodySide()` - 28 edges
8. `tt()` - 27 edges
9. `bp()` - 26 edges
10. `main()` - 26 edges

## Surprising Connections (you probably didn't know these)
- `EXTRACTED / INFERRED / AMBIGUOUS Rules` --semantically_similar_to--> `EXTRACTED/INFERRED/AMBIGUOUS Audit Trail`  [INFERRED] [semantically similar]
  graphify/references/extraction-spec.md → graphify/SKILL.md
- `g()` --calls--> `fades()`  [EXTRACTED]
  cartoon-3d-short/templates/audio/sfx.py → cartoon-3d-short/templates/audio/dsp.py
- `.graphify_transcripts.json` --references--> `Part B - Semantic Extraction (Parallel Subagents)`  [EXTRACTED]
  graphify/references/transcribe.md → graphify/SKILL.md
- `Coverage Object` --references--> `Step B3.5 - Coverage Verification`  [INFERRED]
  graphify/references/extraction-spec.md → graphify/SKILL.md
- `Post-Commit Auto-Rebuild Hook` --semantically_similar_to--> `--watch Folder Watcher`  [INFERRED] [semantically similar]
  graphify/references/hooks.md → graphify/references/add-watch.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **graphify Full Build Pipeline** — graphify_skill_step1_install, graphify_skill_step2_detect, graphify_skill_step3_extract, graphify_skill_step4_build, graphify_skill_step4_5_health, graphify_skill_step5_label, graphify_skill_step6_html_obsidian, graphify_skill_step9_manifest [EXTRACTED 1.00]
- **Partial Coverage Recovery Mechanism** — graphify_references_extraction_spec_coverage_object, graphify_skill_step_b3_5_coverage, graphify_references_update_partial_txt, graphify_skill_stamped_manifest_files, graphify_skill_save_semantic_cache [INFERRED 0.85]
- **Graph Auto-Rebuild Triggers** — graphify_references_add_watch_watch_mode, graphify_references_hooks_post_commit_hook, graphify_references_update_incremental_update [INFERRED 0.75]
- **Reference camera grammar implementation (glide, push-in, kicks, cuts)** — cartoon_3d_short_references_reports_motion_glide, cartoon_3d_short_references_reports_motion_run, cartoon_3d_short_references_reports_motion_push, cartoon_3d_short_references_reports_motion_kickat, cartoon_3d_short_references_reports_motion_camat [EXTRACTED 1.00]
- **Fixes a grade cannot make (shadows, darks, albedo, golden hues, emissive cards)** — cartoon_3d_short_references_reports_grade_blue_violet_shadows, cartoon_3d_short_references_reports_grade_coloured_darks, cartoon_3d_short_references_reports_grade_albedo_targets, cartoon_3d_short_references_reports_grade_golden_hue_gap, cartoon_3d_short_references_reports_grade_emissive_characters [EXTRACTED 1.00]
- **Look-match measurement reports feeding the skill's look targets** — cartoon_3d_short_references_reports_context_look_match_brief, cartoon_3d_short_references_reports_grade_grade_report, cartoon_3d_short_references_reports_motion_motion_report, cartoon_3d_short_skill_look_targets, cartoon_3d_short_skill_look_match_loop [INFERRED 0.85]
- **Character Card Construction v2 Pipeline** — cartoon_3d_short_references_reports_characters_bodyfrontv2, cartoon_3d_short_references_reports_characters_headblob, cartoon_3d_short_references_reports_characters_blobpts, cartoon_3d_short_references_reports_characters_pen_shadedfill, cartoon_3d_short_references_reports_characters_pen_inkring, cartoon_3d_short_references_reports_characters_hatv2, cartoon_3d_short_references_reports_characters_facev2 [EXTRACTED 1.00]
- **Two-Tone Lighting Stack (shade.ts + LIGHTS + per-shot sun)** — cartoon_3d_short_references_reports_lighting_lights_preset, cartoon_3d_short_references_reports_lighting_twotone, cartoon_3d_short_references_reports_lighting_cardshade, cartoon_3d_short_references_reports_lighting_lfb_sunvis, cartoon_3d_short_references_reports_lighting_camera_relative_sun [EXTRACTED 1.00]
- **Reference-vs-Ours Style Gap Reports** — cartoon_3d_short_references_reports_characters, cartoon_3d_short_references_reports_depth, cartoon_3d_short_references_reports_lighting [INFERRED 0.85]
- **InkPass render pipeline (normal pass, edge mask, composite)** — cartoon_3d_short_references_reports_outlines_inkpass, cartoon_3d_short_references_reports_outlines_normal_frag, cartoon_3d_short_references_reports_outlines_mask_frag, cartoon_3d_short_references_reports_outlines_comp_frag, cartoon_3d_short_references_reports_outlines_noink [EXTRACTED 1.00]
- **HD Canvas2D texture painters for the bridge scene** — cartoon_3d_short_references_reports_textures_plankshd, cartoon_3d_short_references_reports_textures_beamhd, cartoon_3d_short_references_reports_textures_stonehd, cartoon_3d_short_references_reports_textures_cobblehd, cartoon_3d_short_references_reports_textures_roofhd, cartoon_3d_short_references_reports_textures_grasshd, cartoon_3d_short_references_reports_textures_facadehd, cartoon_3d_short_references_reports_textures_chainhd, cartoon_3d_short_references_reports_textures_cloudhd, cartoon_3d_short_references_reports_textures_watermarks [EXTRACTED 1.00]
- **2D cartoon characters composited into 3D pirate ship scene** — cartoon_3d_short_references_frames_short01_0180_bandana_pirate_character, cartoon_3d_short_references_frames_short01_0180_parrot_pirate_character, cartoon_3d_short_references_frames_short01_0180_3d_pirate_ship_night_sea, cartoon_3d_short_references_frames_short01_0180_flat_2d_cards_in_3d_world [INFERRED 0.85]
- **Two characters across a cash-laden betting counter forming the scene** — cartoon_3d_short_references_frames_short02_0180_top_hat_gambler, cartoon_3d_short_references_frames_short02_0180_nervous_clerk, cartoon_3d_short_references_frames_short02_0180_betting_parlor_set [INFERRED 0.85]
- **Flat cartoon character, 3D prop and painted night set combine into the cartoon-in-3D look** — cartoon_3d_short_references_frames_short03_0180_nervous_red_shirt_character, cartoon_3d_short_references_frames_short03_0180_red_button_pedestal, cartoon_3d_short_references_frames_short03_0180_night_town_plaza, cartoon_3d_short_references_frames_short03_0180_2d_character_in_3d_world_style [INFERRED 0.85]
- **2D character card composited in painted 3D western world with captions** — cartoon_3d_short_references_frames_short04_0060_cowboy_sheriff_character, cartoon_3d_short_references_frames_short04_0060_old_west_town_set, cartoon_3d_short_references_frames_short04_0060_style_traits, cartoon_3d_short_references_frames_short04_0060_burned_in_caption [INFERRED 0.85]
- **2D Cartoon Characters in Painted 3D World Composition** — cartoon_3d_short_references_frames_short04_0180_cowboy_character, cartoon_3d_short_references_frames_short04_0180_saloon_set, cartoon_3d_short_references_frames_short04_0180_depth_of_field [INFERRED 0.85]
- **Foreground cheer vs background arrival staging in winners room** — cartoon_3d_short_references_frames_short08_0180_cheering_man_character, cartoon_3d_short_references_frames_short08_0180_bucket_hat_man_character, cartoon_3d_short_references_frames_short08_0180_our_winners_wall_setting [INFERRED 0.85]
- **2D bean character composited into painted 3D ship scene** — cartoon_3d_short_references_frames_short12_0060_pirate_bean_character, cartoon_3d_short_references_frames_short12_0060_ship_deck_setting, cartoon_3d_short_references_frames_short12_0060_2d_in_3d_style [INFERRED 0.85]
- **Layered shot: 2D bean-head cards in painted 3D sunset world, crossfaded with a document prop under captions** — cartoon_3d_short_references_frames_short13_0180_bean_head_characters, cartoon_3d_short_references_frames_short13_0180_sunset_countryside_setting, cartoon_3d_short_references_frames_short13_0180_pardon_document_overlay, cartoon_3d_short_references_frames_short13_0180_word_caption [INFERRED 0.85]
- **Flat 2D cards placed in painted 3D world composition (vertical frame, depth haze, caption)** — cartoon_3d_short_references_frames_short14_0060_crowned_leader_cards, cartoon_3d_short_references_frames_short14_0060_opposing_armies_formation, cartoon_3d_short_references_frames_short14_0060_painted_3d_meadow, cartoon_3d_short_references_frames_short14_0060_word_caption [INFERRED 0.85]
- **Pachinko Parlour Scene Composition** — cartoon_3d_short_references_frames_short16_0060_police_officer_character, cartoon_3d_short_references_frames_short16_0060_elderly_pachinko_winner, cartoon_3d_short_references_frames_short16_0060_pachinko_prize_hall_setting [EXTRACTED 1.00]
- **Hand inserting $100 bill into slot machine (gambling story beat)** — cartoon_3d_short_references_frames_short17_0060_flat_black_cartoon_hand, cartoon_3d_short_references_frames_short17_0060_cartoon_hundred_dollar_bill, cartoon_3d_short_references_frames_short17_0060_slot_machine [EXTRACTED 1.00]
- **2D ink-outlined cartoon elements composited in a blurred 3D world with captions** — cartoon_3d_short_references_frames_short18_0180_bean_head_character_red_cap, cartoon_3d_short_references_frames_short18_0180_flip_book_paper_stack, cartoon_3d_short_references_frames_short18_0180_shallow_depth_of_field_background, cartoon_3d_short_references_frames_short18_0180_burned_in_caption [INFERRED 0.85]
- **Moody spotlit stage composition (bulb, ring floor, chair, character)** — cartoon_3d_short_references_frames_short20_0060_dark_stage_hanging_lightbulb, cartoon_3d_short_references_frames_short20_0060_concentric_spiral_floor, cartoon_3d_short_references_frames_short20_0060_wooden_chair_and_bowls_props, cartoon_3d_short_references_frames_short20_0060_translucent_blue_bean_head_character [INFERRED 0.85]
- **Cook's oil calms the storm while the wave sinks the pirates** — cartoon_3d_short_references_sheets_short01_sheet_ship_cook_character, cartoon_3d_short_references_sheets_short01_sheet_storm_oil_broth, cartoon_3d_short_references_sheets_short01_sheet_night_storm_sea, cartoon_3d_short_references_sheets_short01_sheet_pirate_crew [INFERRED 0.85]
- **Underdog Arc: mocked bet -> race won by a nose -> payoff silences room** — cartoon_3d_short_references_sheets_short02_sheet_boater_hat_bettor, cartoon_3d_short_references_sheets_short02_sheet_mocking_regulars, cartoon_3d_short_references_sheets_short02_sheet_milk_run_dairy_horse, cartoon_3d_short_references_sheets_short02_sheet_money_tornado_payoff [INFERRED 0.85]
- **Button mystery arc: clues to reveal** — cartoon_3d_short_references_sheets_short03_sheet_red_shirt_boy, cartoon_3d_short_references_sheets_short03_sheet_glowing_sky_ring, cartoon_3d_short_references_sheets_short03_sheet_scratch_counter, cartoon_3d_short_references_sheets_short03_sheet_central_button, cartoon_3d_short_references_sheets_short03_sheet_empty_town_reveal [INFERRED 0.85]
- **Noon duel beat: gunslinger vs Eddie on main street** — cartoon_3d_short_references_sheets_short04_sheet_red_shirt_gunslinger, cartoon_3d_short_references_sheets_short04_sheet_eddie_old_sheriff, cartoon_3d_short_references_sheets_short04_sheet_western_town_setting, cartoon_3d_short_references_sheets_short04_sheet_reaction_vs_decision_duel_story [EXTRACTED 1.00]
- **Kid sells memories to cure brother** — cartoon_3d_short_references_sheets_short05_sheet_orange_haired_kid, cartoon_3d_short_references_sheets_short05_sheet_jerry_brother, cartoon_3d_short_references_sheets_short05_sheet_hooded_stranger, cartoon_3d_short_references_sheets_short05_sheet_memory_savings_ledger [INFERRED 0.85]
- **Short 06 story arc: fired -> spots ticket pattern -> maps every store -> lottery shuts game** — cartoon_3d_short_references_sheets_short06_sheet_protagonist_yellow_suit, cartoon_3d_short_references_sheets_short06_sheet_number_grid_highlight, cartoon_3d_short_references_sheets_short06_sheet_state_road_map, cartoon_3d_short_references_sheets_short06_sheet_lottery_office_desk [INFERRED 0.85]
- **Short 07 story arc: burial with bell, night ringing, wife's twist** — cartoon_3d_short_references_sheets_short07_sheet_s_holt, cartoon_3d_short_references_sheets_short07_sheet_night_ringing_beat, cartoon_3d_short_references_sheets_short07_sheet_widow, cartoon_3d_short_references_sheets_short07_sheet_twist_ending [INFERRED 0.85]
- **Lottery sting cast and bait ticket** — cartoon_3d_short_references_sheets_short08_sheet_kyle_cashier, cartoon_3d_short_references_sheets_short08_sheet_undercover_customer, cartoon_3d_short_references_sheets_short08_sheet_prize_claims_clerk, cartoon_3d_short_references_sheets_short08_sheet_reel_big_cash_ticket [EXTRACTED 1.00]
- **Short 09 story arc: can't fire, so banish to empty room until they quit** — cartoon_3d_short_references_sheets_short09_sheet_firing_impossible_premise, cartoon_3d_short_references_sheets_short09_sheet_career_development_room, cartoon_3d_short_references_sheets_short09_sheet_sidelined_employee, cartoon_3d_short_references_sheets_short09_sheet_empty_room_isolation_beats, cartoon_3d_short_references_sheets_short09_sheet_grinning_boss [INFERRED 0.85]
- **Couch mystery cast** — cartoon_3d_short_references_sheets_short10_sheet_beanie_burglar, cartoon_3d_short_references_sheets_short10_sheet_paranoid_dad, cartoon_3d_short_references_sheets_short10_sheet_police_officer, cartoon_3d_short_references_sheets_short10_sheet_orange_cat [EXTRACTED 1.00]
- **Inventor proves dragon jar to skeptical emperor** — cartoon_3d_short_references_sheets_short11_sheet_inventor_character, cartoon_3d_short_references_sheets_short11_sheet_emperor_character, cartoon_3d_short_references_sheets_short11_sheet_dragon_jar_seismoscope, cartoon_3d_short_references_sheets_short11_sheet_story_arc [INFERRED 0.85]
- **Ammunition Escalation Arc (solid shot -> langrage -> hot shot -> carcass -> ironclads -> 1000 lb gun)** — cartoon_3d_short_references_sheets_short12_sheet_splinter_cannonball, cartoon_3d_short_references_sheets_short12_sheet_langrage, cartoon_3d_short_references_sheets_short12_sheet_hot_shot, cartoon_3d_short_references_sheets_short12_sheet_carcass_shot, cartoon_3d_short_references_sheets_short12_sheet_ironclad, cartoon_3d_short_references_sheets_short12_sheet_1000lb_cannon [INFERRED 0.85]
- **Pardon setup-to-payoff story arc** — cartoon_3d_short_references_sheets_short13_sheet_knight, cartoon_3d_short_references_sheets_short13_sheet_pardon_document, cartoon_3d_short_references_sheets_short13_sheet_forest_robbery, cartoon_3d_short_references_sheets_short13_sheet_twist_payoff_ending [INFERRED 0.85]
- **Short 14 story arc: 100-year war, standoff, secret question, impossible blueprint, peace** — cartoon_3d_short_references_sheets_short14_sheet_years_at_war_counter, cartoon_3d_short_references_sheets_short14_sheet_battlefield_standoff, cartoon_3d_short_references_sheets_short14_sheet_war_tent_map, cartoon_3d_short_references_sheets_short14_sheet_blacksmith_shop_night, cartoon_3d_short_references_sheets_short14_sheet_blueprint_impossible [EXTRACTED 1.00]
- **Short 16 pachinko explainer: story, setting, cast, style** — cartoon_3d_short_references_sheets_short16_sheet_pachinko_three_shop_loophole, cartoon_3d_short_references_sheets_short16_sheet_pachinko_hall_setting, cartoon_3d_short_references_sheets_short16_sheet_characters, cartoon_3d_short_references_sheets_short16_sheet_style_traits [INFERRED 0.85]
- **Near-miss explainer flow: machine, cutaway, stop list, probability wheel** — cartoon_3d_short_references_sheets_short17_sheet_lucky_7s_slot_machine, cartoon_3d_short_references_sheets_short17_sheet_cutaway_machine_interior, cartoon_3d_short_references_sheets_short17_sheet_virtual_reel_stop_list, cartoon_3d_short_references_sheets_short17_sheet_probability_wheel_xray [INFERRED 0.85]
- **Short 18 story arc: fear question, experiment, result, memory explanation** — cartoon_3d_short_references_sheets_short18_sheet_crash_survivors_group, cartoon_3d_short_references_sheets_short18_sheet_freefall_tower_drop, cartoon_3d_short_references_sheets_short18_sheet_result_lineup, cartoon_3d_short_references_sheets_short18_sheet_brain_memory_room [INFERRED 0.85]
- **Short 19 story arc: forged random-looking checks caught via digit statistics** — cartoon_3d_short_references_sheets_short19_sheet_check_fraud_clerk, cartoon_3d_short_references_sheets_short19_sheet_auditor, cartoon_3d_short_references_sheets_short19_sheet_benfords_law, cartoon_3d_short_references_sheets_short19_sheet_coin_flip_streaks, cartoon_3d_short_references_sheets_short19_sheet_elevator_floors_metaphor [INFERRED 0.85]
- **Steel-ball nap mechanism explained via visual metaphors** — cartoon_3d_short_references_sheets_short20_sheet_steel_ball_nap_trick, cartoon_3d_short_references_sheets_short20_sheet_xray_nervous_system_view, cartoon_3d_short_references_sheets_short20_sheet_sleep_depth_ocean_chart, cartoon_3d_short_references_sheets_short20_sheet_deep_sleep_elevator, cartoon_3d_short_references_sheets_short20_sheet_idea_corkboard [INFERRED 0.85]

## Communities (110 total, 6 thin omitted)

### Community 0 - "Bridge Shot Camera Plan"
Cohesion: 0.07
Nodes (62): boots(), Cam, camAt(), CAMS, CRANE, Crowd, Dof, DOF (+54 more)

### Community 1 - "Town Geometry Builder"
Cohesion: 0.07
Nodes (49): BANNER_COL, bannerGeo(), bannerProp(), bannerTex(), Batch, boxes, boxGeo(), buildTown() (+41 more)

### Community 2 - "Cast FX and Soldiers"
Cohesion: 0.05
Nodes (43): BARE, blank, BODY, CamInfo, CARD, CHEER, CONTACT, creakFx() (+35 more)

### Community 3 - "Synth Instruments"
Cohesion: 0.11
Nodes (31): bp(), fades(), hp(), modal(), phase(), ramp(), rng(), shape() (+23 more)

### Community 4 - "Look-Match Reports to Code"
Cohesion: 0.07
Nodes (34): Characters Report (2D cast vs reference), Bean/Capsule Torso, blobPts(), bodyFrontV2(), Face Library v2 (FACE table, lidded deadpan eyes, no blush/catchlights), faceV2(), hatV2() (shako, cap, hair), headBlob() (+26 more)

### Community 5 - "Audio Mixdown"
Cohesion: 0.11
Nodes (25): _blocks(), dbg(), integrated(), lra(), momentary(), momentary_max(), norm_to(), read_wav() (+17 more)

### Community 6 - "Procedural SFX Generator"
Cohesion: 0.10
Nodes (27): colored(), impulse_train(), ns(), smooth_noise(), widen(), applause(), bird_chirps(), bolt_snap() (+19 more)

### Community 7 - "Painted Texture Generators"
Cohesion: 0.12
Nodes (43): beam(), beamHD(), bed(), blotch(), brick(), brickCol(), cache, chainHD() (+35 more)

### Community 8 - "World Scene and Lights"
Cohesion: 0.07
Nodes (33): flagTex(), SIGN_AT, Stage, SU_SWING, C3, LightPreset, LIGHTS, LOOK (+25 more)

### Community 9 - "Character Body Drawing"
Cohesion: 0.14
Nodes (23): blobPts(), bodyFront(), drawArm(), hang(), sh(), bodySide(), curve(), footStroke() (+15 more)

### Community 10 - "SFX Cue Rendering"
Cohesion: 0.16
Nodes (24): convolve_st(), lp(), make_ir(), pan(), place(), _bounces(), _cheer(), Cue (+16 more)

### Community 11 - "Toon Character Toolkit"
Cohesion: 0.07
Nodes (30): Arms, Blob, Build, BUILD, C3, clamp(), DEF_LIGHT, Expr (+22 more)

### Community 12 - "Outlines and Texture Reports"
Cohesion: 0.08
Nodes (26): Outlines report (ink lines on 3D world), Equivalent full-ink width (EW) scan measurement, Blender Freestyle / Grease Pencil Line Art look, Geometry-edge ink lines (silhouette, depth jump, crease, contact), Painted texture lines in paint.ts, Textures report (surface painting), Texture acceptance checks, beamHD() side beams (+18 more)

### Community 13 - "Face and Pen Primitives"
Cohesion: 0.14
Nodes (25): flotsam(), puddle(), shakoAlone(), splashFx(), swingArm(), dmouth(), ellPts(), eye() (+17 more)

### Community 14 - "World Actors and Fx"
Cohesion: 0.11
Nodes (13): linkTemplate(), Strand, V(), Actor, Fx, BridgeState, easeOut(), ShotDef (+5 more)

### Community 15 - "Crowd and Park Props"
Cohesion: 0.16
Nodes (25): blob(), fkey(), hammerK(), hh(), kidBack(), lidAt(), light2D(), officer() (+17 more)

### Community 16 - "Graphify Update and Hooks"
Cohesion: 0.11
Nodes (20): graphify.watch, needs_update Flag, --watch Folder Watcher, Step 6b - Wiki Export, Coverage Object, Native CLAUDE.md Integration (graphify claude install), Extraction Manifest, graphify hook install/uninstall/status (+12 more)

### Community 17 - "Sound Timeline Events"
Cohesion: 0.14
Nodes (13): amp(), column_distance(), dist_fx(), easeout(), footfalls(), hh(), _lin(), shot_at() (+5 more)

### Community 18 - "Bridge Remotion Composition"
Cohesion: 0.13
Nodes (15): BRIDGE_FRAMES, BridgeShort(), dprOverride(), fpt, fwd, PostToggles, ShotView(), useKit() (+7 more)

### Community 19 - "Colour Grade Shader"
Cohesion: 0.13
Nodes (14): E_CB, E_CR, GRADE_DAY, GRADE_DAY2, GRADE_GOLDEN, GRADE_GOLDEN2, GRADE_STRENGTH, GradeEffect (+6 more)

### Community 20 - "Graphify Query and MCP"
Cohesion: 0.14
Nodes (16): claude_desktop_config.json MCP Config, Step 7d - MCP Server (graphify.serve), MCP Tools (query_graph, get_node, get_neighbors, shortest_path, ...), BFS Traversal Mode, DFS Traversal Mode, /graphify explain, /graphify path (shortest path), graphify query CLI (+8 more)

### Community 21 - "Bridge Collapse Physics"
Cohesion: 0.17
Nodes (17): column(), exprMarch(), viewOf(), amp(), bridgeState(), clamp01(), deckY(), dropU() (+9 more)

### Community 22 - "Ink and DOF Post Pipeline"
Cohesion: 0.14
Nodes (14): Bridge.tsx composer order bloom -> ink -> DOF + tone, Character card Canvas2D outlines (4.6 px), COMP_FRAG tent-filter gamma composite, crease() normal-angle test, Screen-space depth + normal edge pass, Depth of field (DepthOfFieldEffect), Ink colour #0b0a0c near-black, InkEffect (old ink.ts, Laplacian of 1/z) (+6 more)

### Community 23 - "March Music Arranger"
Cohesion: 0.26
Nodes (10): Band, build(), chorus(), melody(), oompah(), _r(), roll(), snare_bar() (+2 more)

### Community 24 - "Short 02 Horse-Race Bet"
Cohesion: 0.16
Nodes (15): Short 02 Contact Sheet (Milk Run Horse-Race Story), Betting Parlor Set (odds chalkboard 'Milk Run 100-1', 'Bets Open' window, ticket-strewn floor), Boater-Hat Bettor Protagonist (green suit, red polka-dot bowtie, breaks piggy bank), Sweating Bookie Teller (green visor, cash stacks, 'No Credit' signs), Farmer Buddy (straw hat, overalls, hillside easel/sign), Hillside Downs Racetrack (striped grandstand, crowd, red-dirt track, finish banner), Circular Iris/Spyglass Vignette Shot (race seen through round frame), Milk Run Dairy-Cart Horse (white horse pulling 'Milk Run Dairy' wagon) (+7 more)

### Community 25 - "Card Shading Materials"
Cohesion: 0.16
Nodes (11): blobMaterial(), CARD_K, cardShade(), GRAD_K, GRAD_KB, TINT_K, CHAR, LFB (+3 more)

### Community 26 - "Graphify Skill Core"
Cohesion: 0.15
Nodes (13): graphify Reference: Add URL and Watch, /graphify add <url>, graphify.ingest.ingest, ./raw Corpus Folder, Supported URL Types (YouTube, Twitter/X, arXiv, PDF, images, webpages), --cluster-only (graphify cluster-only), graphify Reference: Incremental Update and Cluster-Only, EXTRACTED/INFERRED/AMBIGUOUS Audit Trail (+5 more)

### Community 27 - "Short 12 Cannon Ammo"
Cohesion: 0.18
Nodes (13): Short 12 Contact Sheet (Naval Cannon Ammunition), Beat: US Fort Builds Giant Cannon Firing 1000 lb Ball, Destroys Warship, Beat: Pirates' Carcass Shot (Hollow Ball Packed With Tar), Beat: Navy Hot Shot Furnace Heats Cannonballs Red, Beat: Ships Move From Wood to Iron; Shots Bounce Off, Beat: Pirates Fire Langrage (Garbage Barrels), Story: Evolution of Naval Cannon Ammunition (1700s pirates vs Navy), Characters: Striped-Shirt Bandana Pirates, Pirate Captain, Blue-Uniform Navy Sailors (+5 more)

### Community 28 - "Synth Voice Crowd"
Cohesion: 0.23
Nodes (7): babble(), hurrah(), oof(), _track(), vowel_track(), vox(), whoa()

### Community 29 - "Graphify Extraction Spec"
Cohesion: 0.17
Nodes (9): EXTRACTED / INFERRED / AMBIGUOUS Rules, DEEP_MODE, Extraction JSON Schema, Extraction Subagent Prompt, YAML Frontmatter Copy Rule, Hyperedges (max 3 per chunk), semantically_similar_to Edges, graphify.build.build_merge (+1 more)

### Community 30 - "DSP Filters"
Cohesion: 0.23
Nodes (8): biquad(), curve(), kfilt(), peq(), resbank(), reson(), shelf(), gen()

### Community 31 - "Post FX Setup"
Cohesion: 0.18
Nodes (5): Inner(), makeBloom(), toggles(), InkPass, noInkFallback()

### Community 32 - "Graphify Detect and Transcribe"
Cohesion: 0.18
Nodes (10): graphify.transcribe.transcribe_all, graphify Reference: Transcribe Video and Audio, .graphify_transcripts.json, Whisper Model (GRAPHIFY_WHISPER_MODEL), graphify.detect.detect, .graphify_python Interpreter File, .graphify_root Scan Root File, Step 1 - Ensure graphify Is Installed (+2 more)

### Community 33 - "Cartoon Pipeline Overview"
Cohesion: 0.20
Nodes (9): Flat emissive-looking characters (emissive 0.36), fit2.py staged regularised grade fit, GradeEffect (GLSL grade shader, GRADE_DAY / GRADE_GOLDEN), metrics.py per-frame colour metrics, Walk mechanics (bob 3-7 %, lean cycle, planted feet, stride tied to speed), Character modules (toon.ts Pen, cast.ts billboards, cardshade.ts), NOINK layer contract, Post chain (ink -> lens blur -> bloom -> NEUTRAL tone map -> grade) (+1 more)

### Community 34 - "Short 13 Knight Pardons"
Cohesion: 0.29
Nodes (11): Short 13 Contact Sheet: The Knight's Pre-Paid Pardon, Forest Robbery Climax (knight ambushes chest carriers, takes every coin), Iron-Banded Coin Chest, Armored Knight (smug bean-head in plate armor), Medieval Town Setting (half-timbered houses, church spires, donkey cart travel), Pardon Document Prop ('One Crime, Next Week, Forgiven, 40 coins'), Pardon-Selling Priest (red robe, gold stripes), Pardons Market Stall (striped awning, crossed-keys banner) (+3 more)

### Community 35 - "Short 18 Time Slowing"
Cohesion: 0.24
Nodes (10): Short 18 Contact Sheet: Does Time Slow Down When You're Terrified? (Freefall Experiment), Blueprint Hypothesis Diagram (if time slows, can read number), Chrono-2 Wrist Display (flashing red LED digits), Crash Survivors Support Group Scene (slow-motion car crash memory), Freefall Tower Drop Experiment (Lone Star Thrills, Dallas), Normal Tuesday thin notes vs thick frightened-memory stack, Results Lineup: participants could not read the number (418073 board), Scientist Character (white lab coat, glasses, bean head) (+2 more)

### Community 36 - "Short 03 Town Button"
Cohesion: 0.31
Nodes (10): Short 03 Contact Sheet (The Town Button), Police-Cap Guards, Red Button Under Glass Case, Concentric-Circle Walled Town, Empty Town / Crowd Outside Reveal, Bronze Founders Statue, Dimming Glowing Sky Ring, Red-Shirt Boy Protagonist (+2 more)

### Community 37 - "Short 09 Japanese Firing Room"
Cohesion: 0.29
Nodes (10): Short 09 Contact Sheet (Japanese Career Development Room), Career Development Room (oidashi-beya banishment room), Isolation beats: empty desk, ticking clock, Inbox (0), old desk gone, coworkers staring, Fire Employee red button and fire-alarm pun motif, Story premise: firing is near-impossible in Japanese companies, Grinning grey-haired boss (suit, red tie, storage key, sincerity calligraphy), Setting: green-tiled room, open-plan blue-carpet office, night office tower, Sidelined employee doing nothing (scrolling phone, feet on desk) (+2 more)

### Community 38 - "Short 14 Spear vs Shield"
Cohesion: 0.24
Nodes (10): Short 14 Contact Sheet (Spear & Shield Paradox), Battlefield standoff: 10,000 soldiers staring across a border line (day to night time-lapse), Blacksmith (moustached bean-head in orange apron, nightcap), Night blacksmith shop scene: hooded messengers ask 'which is real?', Blueprint reveal: 'Pierces Anything' / 'Pierced By Nothing' stamped IMPOSSIBLE, Spear That Pierces Anything vs Shield Pierced By Nothing (story), Red-robed King (spear) and Teal-robed King (shield), Short 14 style: flat bean-head ink cards in painted 3D medieval world, word-by-word captions, warm forge vs cool night lighting (+2 more)

### Community 39 - "Short 20 Edison Nap Trick"
Cohesion: 0.36
Nodes (10): Short 20 Contact Sheet (Edison Steel-Ball Nap / Hypnagogia), Bean-Head 'You' Character (blue shirt, chair on spiral floor), Deep-Sleep Elevator Metaphor (crash wakes you mid-descent), Hypnagogia (halfway state between awake and sleep), Idea Corkboard (red-string links: key, boot, umbrella -> magnet car), Sleep-Depth Ocean Chart (awake / light / deep sleep, brain waves), Hypnotic Spiral Floor Stage under Hanging Bulb, Steel-Ball Nap Trick (hold steel balls over metal plates, drop wakes you) (+2 more)

### Community 40 - "Trees and Vegetation"
Cohesion: 0.27
Nodes (10): addVeg(), put(), ring(), trunk(), U(), barkMat(), hedgeGeo(), lobeGeo() (+2 more)

### Community 41 - "Ink and Lens Blur Modules"
Cohesion: 0.22
Nodes (6): DEF, InkOptions, NOINK, MAIN, PRE, Stage

### Community 42 - "Graphify Build and Report"
Cohesion: 0.22
Nodes (9): graphify.build.build_from_json, graphify.cluster.cluster, graphify.analyze.god_nodes, GRAPH_REPORT.md, graphify.report.generate, Step 4 - Build Graph, Cluster, Analyze, Step 5 - Label Communities, graphify.analyze.surprising_connections (+1 more)

### Community 43 - "Grade Report and Look Targets"
Cohesion: 0.25
Nodes (8): Burned-in caption band masking, Look-match Study Shared Context Brief, Per-hue albedo chroma targets, Coloured darks instead of black materials (L* 16-22), Golden missing violet/rose hue families, Grade Report: colour and tone, reference vs ours, Look Targets measured from reference, World modules (lights.ts, shade.ts, build.ts, paint.ts, world.ts)

### Community 44 - "Short 01 Ship Cook Storm"
Cohesion: 0.33
Nodes (7): Short01 Contact Sheet (Ship Cook Storm Oil Story), Captain (blue bicorne, mustache), Night Storm Sea with Giant Curling Wave, Pirate Crew and Skull-Sail Pirate Ship, Ship Cook (chef hat bean-head character), Ship Galley Interior (porthole, lantern, pot), Storm Oil Broth (pouring oil to calm waves)

### Community 45 - "Short 05 Memory Shop"
Cohesion: 0.28
Nodes (9): Short05 Contact Sheet (Memory Shop Story), Happiness Gauge / Memory Extraction Machine, Grinning Hooded Stranger (Memory Buyer), Jerry (Sick Younger Brother), Memory Savings Ledger (Years Sold), Memories Bought & Sold Shop, Orange-Haired Kid Protagonist, Rich Buyer in the Bahamas (+1 more)

### Community 46 - "Short 06 Vault Buster Lottery"
Cohesion: 0.33
Nodes (8): Short 06 Contact Sheet (Vault Buster lottery story), Lottery office scene: headset agent says impossible, box of sorted tickets 90% right, Glowing number-grid pattern reveal (singleton numbers highlighted), Bean-head protagonist (yellow suit, lanyard badge), Story: man cracks scratch-lottery number code, Settings: night desk, office tower (fired), convenience store lottery counter, apartment of stacked tickets, ticket printing plant, State road map with every store pinned (clean them out), Vault Buster $2 scratch ticket prop

### Community 47 - "Short 08 Lottery Clerk"
Cohesion: 0.28
Nodes (8): Short 08 Contact Sheet (Lottery Clerk Sting), Clerks vs Everyone Else statistic (clerks win suspiciously often), Kyle (bait-shop cashier, red polo, name tag), Story: clerk pockets winning ticket, caught by undercover lottery sting, Prize-claims clerk (glasses, curly hair), Reel Big Cash scratch ticket ($1,000,000 win), Settings: bait & lottery shop, moonlit yacht fantasy, State Lottery Prize Claims office, Our Winners waiting room, Bucket-hat customer (undercover investigator)

### Community 48 - "Short 10 Creeping Couch"
Cohesion: 0.28
Nodes (8): Short 10 Contact Sheet (Creeping Couch Burglar), Beanie Burglar / Buyer character, Moving Couch Story: burglar slides couch one inch nightly, Orange Tabby Cat character, Paranoid Dad character (glasses, green sweater, baseball bat vigil), Skeptical Police Officer character, Suburban House Set (living room, checkered kitchen, bedroom, porch), Twist Ending: family sells house cheap to the burglar

### Community 49 - "Short 17 Slot Near-Miss"
Cohesion: 0.28
Nodes (8): Short 17 Contact Sheet (Slot Machine Near-Miss), Buddy Character (red cap, gold chain, teasing 'just warming up'), Crack-Open Machine Interior Cutaway (reel unit, circuit boards), Gambler Character (bean head, teal leaf-print shirt, red lanyard), Lucky 7s Progressive Slot Machine Casino Setting, Near-Miss Jackpot Story (two 7s land, third stops one click short), X-ray Wireframe Cabinet with Weighted Probability Wheel, Word-by-Word Bold Centered Captions

### Community 51 - "Graphify Semantic Extraction"
Cohesion: 0.25
Nodes (8): graphify Reference: Extraction Subagent Prompt, graphify.cache.check_semantic_cache, Part B - Semantic Extraction (Parallel Subagents), graphify.cache.save_semantic_cache, Step B0 - Check Extraction Cache, Step B1 - Split Into Chunks, Step B2 - Dispatch All Subagents, Step B3 - Collect, Cache, and Merge

### Community 52 - "Bridge Short README and Script"
Cohesion: 0.25
Nodes (7): Claude Animated Shorts README, Remotion with @remotion/three, Stack: Remotion 4.0.290 + three 0.175 + R3F + postprocessing, The Bridge That Fell for a Song (BridgeShort), Army 'break step on bridges' rule, Bridge Short Script v1, Broughton Suspension Bridge collapse (1831)

### Community 53 - "Frame 20a Nerve Signal"
Cohesion: 0.32
Nodes (8): Reference Frame short20_0060 (translucent figure with glowing brain signal), 2D Flat Character in Painted 3D Scene Style, Bold Single-Word Caption ("part."), Concentric Hypnotic Ring Floor Pattern, Dark Stage Lit by Single Hanging Lightbulb, Glowing Nerve Signal Path (brain to base, x-ray anatomy reveal), Translucent Blue Bean-Head Character with Visible Brain, Wooden Chair and Dish Props (3D painted)

### Community 54 - "Cartoon Short Skill Workflow"
Cohesion: 0.25
Nodes (5): Painted blue-violet cast shadows (lit/shadow ratio ~3.5:1), Cartoon 3D Short Skill, Remotion bundle temp disk gotcha, Final Look Values (light presets, albedos, ink, lens, characters, camera), Opus max verifier scoring

### Community 55 - "Motion Report Camera Grammar"
Cohesion: 0.29
Nodes (8): hammerK (held wind-up, 1-frame strike), keyEnd (stable billboard views per key), lidAt (4-frame shaped blinks, blink on expression swaps), Motion Report: camera grammar and character animation, push (slow dolly push-in on holds), Reactions land 0-3 frames before the word (LEAD), WhipBlur postprocessing effect, Readability traps (swing ropes, flags, rim light, frozen holds)

### Community 56 - "Short 07 Safety Coffin"
Cohesion: 0.39
Nodes (7): Short 07 Contact Sheet (Safety Coffin Bell / S. Holt), Underground Cutaway Grave Shot (soil layers, rope to surface bell), Night Bell Ringing in Snowy Town (nightcap man woken, neighbours argue 'You go / No, you check'), S. Holt (ginger-moustached man buried with a bell), Safety Coffin Bell (grave bell tied by rope to the body), Twist Ending (practiced ring pattern, death certificate, wife skips digging, inherits house and debts settled), Holt's Wife (rocking chair, listens to bell, digs at sunrise)

### Community 57 - "Short 11 Dragon Seismoscope"
Cohesion: 0.36
Nodes (8): Short 11 Contact Sheet (Dragon Jar Earthquake Detector), Bronze Dragon Jar Seismoscope (eight dragons, frogs catching balls), Emperor Character (throne, mocking court), Inventor Character (blue robe, topknot bean-head), Internal Pendulum Cutaway Shot (mechanism explainer), Settings: throne hall, castle gate, moonlit ramparts, prison cell, sunset hillside, ruined palace, Story Arc: court laughs, ball drops at night, nobody felt quake, messenger confirms distant earthquake, Style Traits: 2D bean-head cards in painted 3D world, word-by-word captions, day/night/sunset palettes, ground cross-section shot

### Community 58 - "Short 19 Benford's Law"
Cohesion: 0.32
Nodes (8): Short 19 Contact Sheet (Benford's Law Check Fraud), Auditor character (purple outfit, glasses, hair bun, magnifying glass), Benford's Law (leading-digit 1 most common), Accounts-payable clerk forging checks (yellow-shirt bean-head character), Coin-flip grid: true randomness is streaky (six in a row), Desert State Bank setting ($2,000,000 billboard, drive-through tellers), 19-floor tower elevator metaphor (numbers start at 1, climb through floors), Style: flat ink-outlined bean-head cards in warm desert 3D town, giant 3D digits, sunset palette, word-by-word captions, magnifier lens reveals, jail-bars ending

### Community 60 - "Graphify GitHub and Merge"
Cohesion: 0.29
Nodes (8): graphify Reference: GitHub Clone and Cross-Repo Merge, graphify clone, graphify extract CLI, graphify merge-graphs, Monorepo Multi-Subfolder Extraction, repo Node Attribute, ~/.graphify/repos Clone Directory, Step 0 - GitHub Repos and Multi-Path Merge

### Community 61 - "Story Camera Easing"
Cohesion: 0.33
Nodes (7): templates/bridge source, camAt (camera at frame with kicks), glide (smootherstep ease-in-out camera blend), kickAt (frame-alternating impact kicks), run (camera key blender), Ease-out burst camera grammar (later disproved), story.ts shot plan (SHOTS, CAMS, KICKS, dofAt, FOREGROUND)

### Community 62 - "Frame 01b Pirate Climb"
Cohesion: 0.33
Nodes (5): Reference frame short01_0180: pirate climbing ship rigging at night, 3D wooden pirate ship with masts, rigging and anchor on stormy night ocean, Bandana pirate bean-head character (blue polka-dot bandana, orange shirt, belt), Bold white centered caption 'And up' (word-by-word narration subtitle), Small background pirate with green parrot on head, climbing rope

### Community 63 - "Frame 02b Betting Parlor"
Cohesion: 0.38
Nodes (5): Reference Frame short02_0180 (betting parlor counter scene), Vintage betting parlor set (green counter, stacks of cash, horse painting, red tufted wall, ticket-strewn floor, 'No Credit' sign), Nervous clerk/bookie character (green visor, purple shirt, pens in pocket, sweat drop), Dapper bean-head character (small top hat, red polka-dot bow tie, teal shirt, smug look), Bold white word-by-word caption ('The guy') center-lower in vertical frame

### Community 64 - "Bridge Soundtrack Cues"
Cohesion: 0.29
Nodes (7): March cadence options (MARCH_HZ / marchPhase), Synthesized sound pipeline (timeline.py, sfx_gen.py, music.py, mix.py), Standard mix rule (music +3 dB, SFX -6 dB), Bridge Soundtrack Cue Sheet, Music map: original Bb march at 120 bpm, SFX event table (stomp, deck_flex, bolt_snap, splash_big, stroll_step...), Speech duck keyed from words.json

### Community 65 - "Short 04 Quick-Draw"
Cohesion: 0.33
Nodes (7): Short 04 Contact Sheet (Wild West Quick-Draw Short), Eddie: Mustached Old Cowboy (straw hat, toothpick, green shirt, brown vest), Interior Scenes: Saloon Poker Table and Telegraph Office with Porthole Windows, Story: Why the Gunslinger Who Draws First Loses (Reaction vs Decision), Red-Shirt Black-Hat Gunslinger Character, Style Traits: flat bean-head ink-outlined cards in 3D world, word-by-word captions, bullet slow-mo, golden glow FX, low-angle DOF, day/sunset/night lighting, Painted 3D Western Main Street Setting (saloon, barber pole, Photographs studio, First Bank, desert mesas)

### Community 66 - "Graphify Extra Exports"
Cohesion: 0.38
Nodes (7): cypher.txt, graphify Reference: Extra Exports and Benchmark, Step 7a - FalkorDB Export / Push, Step 7c - GraphML Export, Step 7 - Neo4j Export / Push, Step 7b - SVG Export, Step 8 - Token Reduction Benchmark

### Community 67 - "Graphify AST Extraction"
Cohesion: 0.29
Nodes (5): graphify.extract.extract, Gemini Semantic Extraction Backend, Part A - Structural (AST) Extraction, Part C - Merge AST and Semantic, Step 3 - Extract Entities and Relationships

### Community 68 - "Frame 02a Spyglass"
Cohesion: 0.40
Nodes (6): Reference Frame short02_0060 (Spyglass POV Shot), Bold White Outlined Word Caption, Depth-of-Field Painted 3D Town Background, Distant Coloured Soldier Helmets, Ink-Outlined Flat Cartoon Character Arms, Spyglass Iris Insert Shot

### Community 69 - "Frame 03b Red Button"
Cohesion: 0.40
Nodes (5): Reference Frame short03_0180: Character Reaching for Red Button Under Glass Dome, Nervous Bean-Head Character (red shirt, round glasses, sweat drop), Night-Time 3D Town Plaza Setting (blue dusk, lit windows, street lamp, depth-of-field), Red Button on Stone Pedestal Under Glass Bell Jar, Bold Word-by-Word Caption Overlay (white text, black outline)

### Community 70 - "Frame 04b Saloon Poker"
Cohesion: 0.40
Nodes (6): Reference Frame short04_0180 (Saloon Poker Table), Anachronistic Smartphone Prop Gag, Worried Cowboy Bean-Head Character, Depth-of-Field Blurred Background, 3D Western Saloon Poker Table Set, Single-Word Outlined Caption Style

### Community 71 - "Frame 08b Winners Wall"
Cohesion: 0.40
Nodes (5): Reference Frame short08_0180 (Winners Wall Waiting Room), Grumpy Bucket-Hat Man in Doorway, Bold White Burned-In Caption ('from the store.'), Cheering Bean-Head Man in Brown Suit (arms raised, grinning), Lottery Office 'OUR WINNERS' Yellow Wall with Prize Portraits

### Community 72 - "Frame 11b Night Village"
Cohesion: 0.40
Nodes (6): Foreground Barred Window Framing (Dungeon POV), Bean-Head Cartoon Character in Blue Robe, Burned-In Single-Word Caption ('screaming'), Short11 Frame 0180: Night Village Seen Through Barred Window, Black Ink Outline Painted Style, Moonlit Night Village Setting with Torches and Spiral Hill Road

### Community 73 - "Frame 12a Shot Crate"
Cohesion: 0.40
Nodes (5): Short12 Frame 0060: Pirate at SHOT Crate on Ship Deck, Bean-head Pirate Character (tricorn hat, maroon coat, unimpressed look), 3D Pirate Ship Deck Setting (plank deck, rail, cannon, sail, rock-pillar islands, blue sky), SHOT Ammunition Crate Prop, Single-word Bold Caption ('afford')

### Community 74 - "Frame 12b Carcass Crate"
Cohesion: 0.40
Nodes (5): Wooden 'CARCASS - Keep From Flame' crate with straw, Short12 Frame 0180 (Carcass crate on pirate ship), Bean-head character peeking from crate (stick limbs, round dark hands), Pirate ship deck setting with purple dusk sky, Bold white word-by-word caption ('the pirates')

### Community 75 - "Frame 13b Pardon Document"
Cohesion: 0.47
Nodes (6): Reference Frame short13_0180 (Pardon document over sunset road), Flat Bean-Head Cartoon Characters (smug foreground figure in red robe, robed figure walking away), Crossfade / Double-Exposure Transition Between Shots, Medieval Pardon Document Overlay ('absolves the bearer of one crime to be committed next week', Forgiven stamp), Golden-Hour Countryside Road with Fences and Distant Castle Silhouette, Bold White Word-by-Word Caption ('for was') Center Screen

### Community 76 - "Frame 16a Pachinko Police"
Cohesion: 0.40
Nodes (4): Elderly Pachinko Winner Carrying Ball Boxes, Short16 Frame 0060: Prize Hall Pachinko Entrance, Japanese Pachinko Prize Hall Night Setting, Police Officer Bean-Head Character

### Community 77 - "Frame 17a Slot Feeding"
Cohesion: 0.53
Nodes (6): Short17 Frame 0060: Feeding $100 Bill Into Slot Machine, Cartoon $100 Bill With Smiley Bean-Head Portrait, Casino Slot Row Setting (blurred red stools, depth of field), Flat Black Ink Cartoon Hand (2D card in 3D scene), Cartoon Slot Machine (red cabinet, 7s reels, red SPIN button, green-glow bill acceptor), Bold Single-Word Narration Caption ("hundred,")

### Community 78 - "Frame 18a Support Group"
Cohesion: 0.40
Nodes (6): Flat Bean-Head Cartoon Characters With Name Tags, Contrast Reaction Gag (Grumpy Character Among Cheerful Group), Short18 Frame 0060: Crash Survivors Support Group, Ink-Outlined 3D Interior Set, Crash Survivors Support Group Scene, Single-Word Bold Outlined Caption

### Community 79 - "Frame 19a Hotel Floors"
Cohesion: 0.40
Nodes (6): Desert Town Setting (palms, cacti, police car), Floor Number Overlay (1-14 on facade), Short19 Frame 0060: Numbered Hotel Tower, Ink-Outlined Painted 3D Architecture, Tiny Bean-Head Characters for Scale, Bold Single-Word Caption ('floors.')

### Community 80 - "Frame 19b Office Cheques"
Cohesion: 0.53
Nodes (5): Reference Frame short19_0180: Office Worker at Desk by Sunset Window, Bean-Head Office Character (brown hair, yellow shirt, striped tie, smug side-eye), Window Props: Cheque-like Slips with Numbered Markers 1-4, Office Set: Wooden Desk, Lamp, Teal Chair, Floor-to-Ceiling Window over Blurred Desert at Sunset, Bold White Word-by-Word Caption with Black Outline ("he avoided")

### Community 81 - "Short 15 Painkillers"
Cohesion: 0.40
Nodes (5): Short 15 Contact Sheet: How Painkillers Find the Pain, Bean-head kid character (brown hair, purple shirt), Story: how does a painkiller know where the pain is (headache), Capsule pill character (teal bead cap, white body, stick limbs), Style: flat 2D cards in painted 3D sets, red fleshy palette, symmetric arched corridor, signage gags, word-by-word captions

### Community 82 - "Reference Style Bible"
Cohesion: 0.33
Nodes (4): Reference format (1080x1920, 3.7 words/s, -14 LUFS, word captions), 2D characters in 3D toon environments, Reference Channel Style Bible, Master loudness (-15.0 LUFS, -1.2 dBTP, look-ahead limiter)

### Community 83 - "Frame 01a Ship Deck"
Cohesion: 0.50
Nodes (5): Reference Frame short01_0060 (Ship Deck 'steer' Crossfade), Flat Bean-Head Cartoon Characters (Captain in Bicorne, Chef in Toque), Semi-Transparent Crossfade Scene Transition, 3D Sailing Ship Deck Setting, Bold Single-Word Caption ('steer')

### Community 84 - "Frame 04a Cowboy Sheriff"
Cohesion: 0.50
Nodes (4): Reference Frame short04_0060 (Cowboy Sheriff on Western Street), Burned-in Caption 'After you.' (bold white text with dark outline, lower-center), Flat Bean-Head Cowboy Sheriff Character (straw hat, mustache, chewing straw, brown vest, holster, stick legs), Painted 3D Old West Town Street (red Feed store barn, Land Office facade, telegraph pole, dirt road)

### Community 85 - "Frame 05b Bedtime Memory"
Cohesion: 0.50
Nodes (5): Short05 Frame 0180 - Bedtime Bedroom Scene, Orange-Haired Bean-Head Boy Character, Bold Single-Word Caption ('bedtime'), Night Bedroom Set with Blue Lighting, Floating Polaroid Memory Photo (Boy and Frog on Dock)

### Community 86 - "Frame 07a Graveyard Bell"
Cohesion: 0.50
Nodes (4): Reference Frame short07_0060: Snowy Night Graveyard with Bell, Bold Centered Word-by-Word Captions ("The guy"), Graveside Bell on Rope (safety-coffin bell motif), Snowy Night Graveyard Setting (tombstones, crosses, picket fence, lit-window house)

### Community 87 - "Frame 07b Coffin Parlor"
Cohesion: 0.50
Nodes (4): Short07 Frame 0180: Man in coffin with IOU notes, Bold white outlined caption ('He owed money'), Mustached bean-head debtor in black suit sitting up in coffin, Cozy 3D parlor interior (floral wallpaper, window to town, rainbow rug, wooden coffin on trestles)

### Community 88 - "Frame 08a Cashier Iris"
Cohesion: 0.50
Nodes (5): Short08 Frame 0060 (Iris Close-up of Clerk), Bean-head Cashier Character, Circular Iris Spotlight Framing, Scratch-off Lottery Ticket Prop, Word-by-word Bold Caption

### Community 89 - "Frame 09b Night Office"
Cohesion: 0.50
Nodes (5): Reference Frame short09_0180: Night Office Tower Cutaway, Bean-Head Cartoon Office Workers, Bold Outlined Word Caption, Dusk City Skyline Background, Warm Lit Window Focal Point

### Community 90 - "Frame 10a Kitchen"
Cohesion: 0.50
Nodes (4): Bean-Head Glasses Character (green body, stick legs), Short10 Frame 0060: Kitchen Scene, Retro 3D Kitchen Set (yellow walls, teal checker floor), Single-Word Bold Caption Overlay

### Community 91 - "Frame 10b Night Watch"
Cohesion: 0.50
Nodes (5): Reference Frame short10_0180 (Night Watch on Couch), Bean-head character with headlamp cap, glasses, green puffer jacket and baseball bat, Bold white single-word caption with black outline, Thick ink outlines with cool blue night lighting and warm lamp accent, Night living room with red couch and moonlit window

### Community 92 - "Frame 11a Dragon Frog"
Cohesion: 0.50
Nodes (4): Open-Mouthed Cartoon Frog Character, Dragon-and-Frog Vessel (likely Zhang Heng seismoscope), Short11 Frame 0060: Frog Beneath Dragon Vessel, Palace Throne Hall Setting (rose window, red drapes)

### Community 93 - "Frame 13a Pardons Stall"
Cohesion: 0.50
Nodes (5): Short13 Frame 0060: Medieval Pardons Stall Queue, Bean-Head Villager Queue, Bold Word Caption Overlay ('for hours'), Medieval Town Backdrop with Church Spire, Pardons Stall (indulgence seller)

### Community 94 - "Frame 14a Two Armies"
Cohesion: 0.60
Nodes (5): Short14 Frame 0060: Two Armies Face Off Across a Dirt Road, Crowned King Characters (2D Bean-Head Cards), Opposing Red vs Teal Army Formations, Painted 3D Meadow With Dirt Road and Distant Castles, Single-Word Bold Caption ("marched")

### Community 95 - "Frame 14b Blacksmith Forge"
Cohesion: 0.50
Nodes (5): Mustached Bean-Head Blacksmith Character, Medieval Forge Workshop Set (forge, anvil, half-timbered walls), Short14 Frame 0180: Blacksmith at Forge, Warm Orange Firelight Lighting, Single-Word Bold Outlined Caption

### Community 96 - "Frame 15a Brain Not Included"
Cohesion: 0.60
Nodes (5): Reference Frame short15_0060 (Brain Not Included), Bold Single-Word Caption ('brain'), 'BRAIN / NOT INCLUDED' Callout Label, Dark Blue Capsule Creature with Nerve-Net Circles, Red Organic Tunnel Interior with Circular Portals (Blurred DOF)

### Community 97 - "Frame 16b Prize Hall"
Cohesion: 0.50
Nodes (5): Flat Bean-Head Cartoon Characters (queue + smiling walker), Burned-in Word Caption ('prizes.'), Short16 Frame 0180: Pachinko Prize Hall Street at Night, Neon Night Palette with Tilt-Shift Depth of Field, Pachinko Prize Hall Setting

### Community 98 - "Frame 18b Flip-Book"
Cohesion: 0.50
Nodes (5): Reference frame short18_0180 (flip-book paper stack with tower scene), Bean-head cartoon character in backwards red cap and yellow shirt, Burned-in bold white caption word ('in slow') with black outline, Flip-book paper stack on a stand with an illustrated tower/ladder scene, Shallow depth-of-field blurred 3D room background (wood floor, red car)

### Community 99 - "Frame 20b Magnet Car"
Cohesion: 0.50
Nodes (5): Bean-head cartoon presenter character, Bold white word-by-word caption, Reference Frame short20_0180: Presenter Holds Magnet Car Sketch, Magnet Car! notepad sketch (perpetual-motion gag), Dark room stage with hanging bulb spotlight and ringed floor

### Community 100 - "Short 16 Pachinko Loophole"
Cohesion: 0.50
Nodes (5): Short 16 Contact Sheet: Pachinko Prize Loophole, Cartoon Cast: Orange Player, Clerk, Sunglasses Man, Police Officer, Neon Pachinko Hall and Tokyo Night Street Setting, Pachinko Three-Shop Loophole (story topic), Short 16 Visual Style: 2D Cards in Neon 3D World

### Community 102 - "Frame 03a Ladder Climb"
Cohesion: 0.67
Nodes (3): Short03 Frame 0060: Ladder Climb on Blue Wall, Bean-Head Worker Character (yellow beanie, glasses), Bold White Outlined Word Subtitle

### Community 103 - "Frame 05a Rainy Bike Fall"
Cohesion: 0.50
Nodes (4): Short05 Frame 0060: Rainy Night Bike Fall Outside Shop, Flat Bean-Head Cartoon Characters (Short05), Rainy Night Street with Lit Shopfront, Bold Outlined Word-by-Word Caption

### Community 104 - "Frame 06a Ticket Match-3"
Cohesion: 0.67
Nodes (4): Reference frame short06_0060: Vault Buster scratch-off ticket close-up, Match-3-amounts win mechanic (three $5 = $5 prize), Vault Buster scratch-off lottery ticket (prop), Word-by-word narration caption overlay

### Community 105 - "Frame 06b Number Grid"
Cohesion: 0.67
Nodes (4): Word-by-word Caption Overlay ('once.'), Short06 Frame 0180: Stacked Lottery Ticket Number Grids, Gold Coin / Roulette Wheel Emblem with Coin Stacks, Lottery Ticket Number Grid with Highlighted Picks

### Community 106 - "Frame 09a Office Slacker"
Cohesion: 0.67
Nodes (4): Flat Bean-Head Cartoon Characters (desk slacker and leaning boss), Short09 Frame 0060: Office Slacker Caught on Phone, Green Tiled 3D Office Room with Clock and Sunbeam, Bold White Outlined Word-by-Word Caption

## Ambiguous Edges - Review These
- `Bean-Head Office Character (brown hair, yellow shirt, striped tie, smug side-eye)` → `Window Props: Cheque-like Slips with Numbered Markers 1-4`  [AMBIGUOUS]
  cartoon-3d-short/references/frames/short19_0180.jpg · relation: conceptually_related_to

## Knowledge Gaps
- **201 isolated node(s):** `.graphify_python Interpreter File`, `graphify.detect.detect`, `Gemini Semantic Extraction Backend`, `graphify.cache.check_semantic_cache`, `Step B1 - Split Into Chunks` (+196 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 452 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Characters Report (2D cast vs reference)` connect `Look-Match Reports to Code` to `Cast FX and Soldiers`, `Toon Character Toolkit`?**
  _High betweenness centrality (0.015) - this node is a cross-community bridge._
- **What connects `.graphify_python Interpreter File`, `graphify.detect.detect`, `Gemini Semantic Extraction Backend` to the rest of the system?**
  _201 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Bridge Shot Camera Plan` be split into smaller, more focused modules?**
  _Cohesion score 0.07191316146540028 - nodes in this community are weakly interconnected._
- **Why does `cardShade() (shade.ts)` connect `Look-Match Reports to Code` to `Cast FX and Soldiers`?**
  _High betweenness centrality (0.005) - this node is a cross-community bridge._
- **Should `Town Geometry Builder` be split into smaller, more focused modules?**
  _Cohesion score 0.07402597402597402 - nodes in this community are weakly interconnected._
- **Should `Cast FX and Soldiers` be split into smaller, more focused modules?**
  _Cohesion score 0.0467687074829932 - nodes in this community are weakly interconnected._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Bean-Head Office Character (brown hair, yellow shirt, striped tie, smug side-eye)` and `Window Props: Cheque-like Slips with Numbered Markers 1-4`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._