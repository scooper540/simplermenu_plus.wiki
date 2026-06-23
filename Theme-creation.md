When starting SMP on Linux system, the framebuffer resolution is used to display the content in fullscreen.

In case of Windows platform, you have to define the resolution in config.ini :
```
screenWidth=854
screenHeight=480
screenDepth=16
```

# Simplermenu_plus screens
SMP has the following screens:
- System view: Top menu for system selection. 
  - Normal mode: Fullscreen image of the current system
  - Grid mode: Mini picture of systems 
- Settings view: Used for Application settings, System configuration and ROM Configuration
- Rom list view: Used to display rom in the selected system.

# Theme
Themes are stored in themes folder.

Each theme is stored on his own folder with a theme.ini file.
Theme.ini contains the following categories:
- [GENERAL] : Baseline for all resolution
- [GENERAL_****W****_****H****] where W: screen width resolution, H: screen height resolution. This category contains overriding of GENERAL for specific resolution
- [__SYSTEM_NAME__] : Each system found by systems.json during Rom List generation is searched on this category during in System View

## Content of [__SYSTEM_NAME__]
Example:
```
[APPS]
name = Apps
logo = resources/apps.png
```
name : Displayed in Grid mode

logo : Relative path to picture to be displayed (in Normal mode the picture is stretched to full screen)

## Content of [GENERAL]
General contains all styles settings for the theme (values can be overridden depending of screen resolution).

Some key are optional. When key is not defined, the feature is not enabled.

| Key Name | View | Mandatory/Optional | Description |
|----------|------|--------------------|-------------|
| `is_grid` | System | Optional | Enables grid view when set to `on`. |
| `items_font_color` | Settings | Mandatory | Font color for items in settings mode. |
| `selected_item_font_color` | Settings | Mandatory | Font color for the selected item in settings mode. |
| `rom_items_font_color` | ROM List | Mandatory | Font color for items in the ROM/game list. |
| `rom_selected_item_font_color` | ROM List | Mandatory | Font color for the selected item in the ROM/game list. |
| `background` | ROM List| Mandatory | Path to the ROM List background image. |
| `settings_font` | Settings | Mandatory | Font used in settings screens. |
| `settings_background` | Settings | Mandatory | Background image for settings screens. |
| `font` | Global | Mandatory | Main font used throughout the theme. |
| `font_size` | Global | Mandatory | Main font size. |
| `icon_scale` | Global | Mandatory | Scale factor applied to favorite and battery pictures. Useful to override per resolution |
| `batt_x` | Battery | Mandatory | X position of the battery icon. |
| `batt_y` | Battery | Mandatory | Y position of the battery icon. |
| `batt_1` | Battery | Mandatory | Battery icon for low charge (~20%). |
| `batt_2` | Battery | Mandatory | Battery icon for ~40%. |
| `batt_3` | Battery | Mandatory | Battery icon for ~60%. |
| `batt_4` | Battery | Mandatory | Battery icon for ~80%. |
| `batt_5` | Battery | Mandatory | Battery icon for ~100%. |
| `batt_charging` | Battery | Mandatory | Battery icon displayed while charging. |
| `display_game_count` | System | Mandatory | Shows game count in the selected system if value is set to 1. |
| `game_count_font` | Game Count | Optional | Font used to display game count. |
| `game_count_font_size` | Game Count | Optional | Font size of game count display. |
| `game_count_font_color` | Game Count | Optional | Font color of game count display. |
| `game_count_x` | Game Count | Optional | X position of game count. |
| `game_count_y` | Game Count | Optional | Y position of game count. |
| `game_count_alignment` | Game Count | Optional | Alignment of game count text. |
| `textX_font` | Text | Optional | Font used for generic text fields (`text1`, `text2`). |
| `game_list_alignment` | Game List | Optional | Alignment of items in the game list. |
| `game_list_x` | Game List | Optional | X position of the game list. |
| `game_list_y` | Game List | Optional | Y position of the game list. |
| `game_list_w` | Game List | Optional | Width of the game list area. |
| `game_list_bg_item` | Game List | Optional | Background image for list items. |
| `game_list_bg_item_selected` | Game List | Optional | Background image for selected item. |
| `game_list_bg_item_w` | Game List | Optional | Width of list item background. |
| `game_list_bg_item_h` | Game List | Optional | Height of list item background. |
| `transparent_shading` | Game List | Optional | Enables transparent shading. |
| `items` | Game List | Optional | Number of visible items. |
| `items_separation` | Game List | Optional | Spacing between items. |
| `art_x` | Game Art | Optional | X position of game artwork. |
| `art_y` | Game Art | Optional | Y position of game artwork. |
| `art_max_w` | Game Art | Optional | Maximum artwork width. |
| `art_max_h` | Game Art | Optional | Maximum artwork height. |
| `art_text_font_size` | Game Art | Optional | Font size for artwork text. |
| `system_w` | System | Optional | Width of system image. |
| `system_h` | System | Optional | Height of system image. |
| `system_x` | System | Optional | X position of system image. |
| `system_y` | System | Optional | Y position of system image. |
| `text1_font_size` | Section Title | Optional | Font size of section name. |
| `text1_x` | Section Title | Optional | X position of section name. |
| `text1_y` | Section Title | Optional | Y position of section name. |
| `text1_alignment` | Section Title | Optional | Alignment of section title. |
| `text2_font_size` | Pagination | Optional | Font size of page counter. |
| `text2_x` | Pagination | Optional | X position of page counter. |
| `text2_y` | Pagination | Optional | Y position of page counter. |
| `text2_alignment` | Pagination | Optional | Alignment of pagination text. |
| `fullscreen_footer_on_top` | Fullscreen | Optional | Moves footer to top if enabled. |
| `game_list_position_in_full` | Fullscreen | Optional | Game list position in fullscreen mode. |
| `items_in_fullscreen_mode` | Fullscreen | Optional | Number of items in fullscreen view. |
| `colorful_fullscreen_menu` | Fullscreen | Optional | Enables colored fullscreen background. |
| `favorite_indicator` | Misc | Optional | Icon for favorite games. |
| `display_section_group_name` | Misc | Optional | Displays section group name. |
| `section_groups_folder` | Misc | Optional | Folder for section groups. |
| `settings_item_size` | Settings | Optional | Size of settings items. |
| `settings_title_size` | Settings | Optional | Size of settings titles. |
| `settings_item_start_x` | Settings | Optional | X start position for settings items. |
| `settings_item_start_y` | Settings | Optional | Y start position for settings items. |
| `settings_item_step_y` | Settings | Optional | Vertical spacing between settings items. |
| `settings_item_per_page` | Settings | Optional | Items per settings page. |
| `theme_grid_col_count` | Grid | Optional | Number of columns in grid mode. |
| `theme_grid_row_count` | Grid | Optional | Number of rows in grid mode. |
| `theme_grid_text_system_color` | Grid | Optional | Text color in grid mode. |
| `theme_grid_img_system_background` | Grid | Optional | Background image in grid mode. |
| `theme_grid_text_system_font_path` | Grid | Optional | Font for grid labels. |
| `theme_grid_text_system_font_size` | Grid | Optional | Font size for grid labels. |
| `theme_grid_text_system_color_selected` | Grid | Optional | Color for selected grid item. |
| `theme_grid_img_system_w` | Grid | Optional | Grid image width. |
| `theme_grid_img_system_h` | Grid | Optional | Grid image height. |
| `theme_grid_img_system_start_x` | Grid | Optional | Grid start X position. |
| `theme_grid_img_system_start_y` | Grid | Optional | Grid start Y position. |
| `theme_grid_img_system_increment_col` | Grid | Optional | Column spacing. |
| `theme_grid_img_system_increment_row` | Grid | Optional | Row spacing. |
| `theme_grid_img_system_bg` | Grid | Optional | Grid item background. |
| `theme_grid_img_system_bg_selected` | Grid | Optional | Selected grid item background. |
| `theme_grid_img_system_bg_w` | Grid | Optional | Grid background width. |
| `theme_grid_img_system_bg_h` | Grid | Optional | Grid background height. |
| `theme_grid_img_system_x` | Grid | Optional | Grid image X offset. |
| `theme_grid_img_system_y` | Grid | Optional | Grid image Y offset. |
| `theme_grid_text_system_x` | Grid | Optional | Grid text X position. |
| `theme_grid_text_system_y` | Grid | Optional | Grid text Y position. |