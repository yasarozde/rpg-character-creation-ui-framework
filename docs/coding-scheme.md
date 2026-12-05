# Coding Scheme (v0.1, draft)

Each row in `data/screens-template.csv` describes one screen or sub-screen of a character-creation flow. Unless a variable says otherwise, choose one value; use `unclear` if you cannot decide and explain it in `notes`.

## A. Identification

| Variable | Definition | Values |
| --- | --- | --- |
| `game_id` | Short stable identifier you choose | text |
| `release_year` | Year of release of the analysed version | YYYY |
| `platform` | Platform analysed | pc, console, mobile, other |
| `screen_id` | Order of the screen within the flow | integer |
| `screen_purpose` | What the player decides here | appearance, class_or_role, attributes, background, name, summary, other |

## B. Menu structure and navigation

| Variable | Definition | Values |
| --- | --- | --- |
| `menu_layout` | Dominant arrangement of controls | list, tabs, grid, wheel, slider_panel, free_form |
| `menu_depth` | Number of levels to reach the deepest option | integer |
| `option_count_visible` | Options visible at once without scrolling | integer |
| `navigation_cues` | Clear indication of where the player is in the flow | none, partial, clear |
| `can_go_back_without_loss` | Changes survive when moving back | yes, no, unclear |

## C. Visual hierarchy

| Variable | Definition | Values |
| --- | --- | --- |
| `primary_focus` | What draws attention first | character_model, menu, text, decoration |
| `hierarchy_clarity` | How clearly importance is signalled by size, contrast and position | low, medium, high |
| `default_visibility` | Is the pre-selected option easy to override | low, medium, high |

## D. Typography, colour and iconography

| Variable | Definition | Values |
| --- | --- | --- |
| `type_legibility` | Legibility of option labels at normal viewing distance | low, medium, high |
| `palette_character` | Overall colour mood of the interface | muted, saturated, monochrome, themed |
| `contrast_issue` | Notable contrast problem on controls or labels | yes, no |
| `icon_clarity` | Icons are understandable without text | low, medium, high |

## E. Options and representation

| Variable | Definition | Values |
| --- | --- | --- |
| `body_options` | Range of body forms offered | single, binary, several, continuous |
| `skin_tone_range` | Range of skin tones offered | narrow, moderate, wide, continuous |
| `facial_feature_control` | Control over facial features | preset_only, presets_plus_sliders, detailed |
| `option_labelling` | How identity-related options are named | neutral, stereotyped, mixed, unclear |
| `gender_option_structure` | How gender is presented | fixed_binary, binary_with_free_traits, open, none |
| `missing_option_workaround` | Player can express something not in the options | yes, no, unclear |

## F. Cognitive load

| Variable | Definition | Values |
| --- | --- | --- |
| `info_density` | Amount of information per screen | low, medium, high |
| `jargon_level` | Game-specific terms needed to understand options | low, medium, high |
| `explains_consequences` | Screen explains what a choice will do | none, partial, clear |
| `time_to_complete_min` | Minutes to complete the flow, if timed | number |

## G. Notes

| Variable | Definition | Values |
| --- | --- | --- |
| `coder_id` | Anonymous coder code (for example C1) | text |
| `notes` | Short free-text reasoning | text |

## Reliability

When possible, have two coders annotate the same screens independently and report agreement (for example Cohen's kappa) per variable. Revise variable definitions where agreement is low.
