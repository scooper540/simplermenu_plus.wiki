When starting SMP on Linux system, the framebuffer resolution is used to display the content in fullscreen.

In case of Windows platform, you have to define the resolution in config.ini :
```
screenWidth=854
screenHeight=480
```

# Simplermenu_plus screens
SMP has the following screens:
- Section view: Top menu of SMP with sections selection
- System view: Menu for system selection. 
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
- [SECTION_SECTIONNAME] : Each section found in sections.json must have his category in theme.ini prepend by SECTION_ Example: [SECTION_ALL]

Sections.json contains a list of nodes with following attributes:
- name: name of the section -> used to match in theme.ini (see below)
- action:
  - SYSTEMS -> All systems
  - SYSTEMS-CATEGORY -> Filter system by CATEGORY from systems.json
  - ROMLIST-SYSTEM -> Display ROMLIST screen for SYSTEM
  - MENU-TOPIC -> Display MENU screen for TOPIC

## Content of [SECTION_ALL]
Example:
```
[SECTION_ALL]
name = All games
logo = resources/apps.png
or
logo_unselected = resources/general/ic-favorite-n.png
logo_selected = resources/general/ic-favorite-f.png
```
name : Displayed in Section view

logo : Relative path to picture to be displayed (selected and unselected)

OR

logo_selected / logo_unselected : Relative path to picture to be displayed (selected or unselected) -> this is useful in case of same background image for all sections

## Content of [__SYSTEM_NAME__]
Example:
```
[APPS]
name = Apps
logo = resources/apps.png
OR
logo_unselected = resources/general/ic-favorite-n.png
logo_selected = resources/general/ic-favorite-f.png
```
name : Displayed in Grid mode

logo : Relative path to picture to be displayed (in Normal mode the picture is stretched to full screen)

OR

logo_selected / logo_unselected : Relative path to picture to be displayed (selected or unselected) -> this is useful in case of same background image for all systems

## Content of [GENERAL]
General contains all styles settings for the theme (values can be overridden depending of screen resolution).

Some key are optional. When key is not defined, the feature is not enabled.

**Use font supporting UTF-8 Encoding (Chinese and Vietnamese character support at least!**

Text Alignment:
- 0: Left (text start at X)
- 1: Center (text center at X)
- 2: Right (text ends at X)

| Key Name | View | Mandatory/Optional | Description |
|----------|------|--------------------|-------------|
| `items_font_color` | Settings | Mandatory | Font color for items in settings mode. |
| `selected_item_font_color` | Settings | Mandatory | Font color for the selected item in settings mode. |
| `rom_items_font_color` | ROM List | Mandatory | Font color for items in the ROM/game list. |
| `rom_selected_item_font_color` | ROM List | Mandatory | Font color for the selected item in the ROM/game list. |
| `background` | ROM List | Mandatory | Path to the ROM List background image. |
| `help_file` | Settings | Mandatory | Path to the Help image to display in settings menu. |
| `settings_font` | Settings | Mandatory | Font used in settings screens. |
| `settings_background` | Settings | Mandatory | Background image for settings screens. |
| `font` | Global | Mandatory | Main font used throughout the theme. |
| `font_size` | Global | Mandatory | Main font size. |
| `batt_x` | Battery | Mandatory | X position of the battery icon. |
| `batt_y` | Battery | Mandatory | Y position of the battery icon. |
| `batt_w` | Battery | Mandatory | Width to scale the icon. |
| `batt_h` | Battery | Mandatory | Height to scale the icon |
| `batt_1` | Battery | Mandatory | Battery icon for low charge (~20%). |
| `batt_2` | Battery | Mandatory | Battery icon for ~40%. |
| `batt_3` | Battery | Mandatory | Battery icon for ~60%. |
| `batt_4` | Battery | Mandatory | Battery icon for ~80%. |
| `batt_5` | Battery | Mandatory | Battery icon for ~100%. |
| `batt_charging` | Battery | Mandatory | Battery icon displayed while charging. |
| `display_game_count` | System | Mandatory | Shows game count in the selected system if value is set to 1. |
| `game_count_font_color` | System | Optional | Font color of game count display. |
| `game_count_x` | System | Optional | X position of game count. |
| `game_count_y` | System | Optional | Y position of game count. |
| `game_count_alignment` | System | Optional | Alignment of game count text. |
| `game_list_x` | Rom List | Mandatory | Start X position of the game list. |
| `game_list_y` | Rom List | Mandatory | Start Y position of the game list. |
| `game_list_w` | Rom List | Mandatory | Maximum width of the rom name. If rom name exceed, then the text is scrolling. |
| `game_list_text_item_offset_x` | Rom List | Mandatory | Add this offset pixel when drawing text item. Usefull in conjuction of background image |
| `game_list_text_item_offset_y` | Rom List | Mandatory | Add this offset pixel when drawing text item. Usefull in conjuction of background image |
| `items` | Rom List | Mandatory | Number of games per page in the list. |
| `items_separation` | Rom List | Mandatory | Vertical spacing between each game in the list. |
| `game_list_bg_item` | Rom List | Optional | Background image for each rom. If not set, no background image behind rom name. |
| `game_list_bg_item_selected` | Rom List | Optional | Background image for selected rom. If not set, no background image behind rom name. |
| `game_list_bg_item_w` | Rom List | Optional | Scale to width value of the rom background.  |
| `game_list_bg_item_h` | Rom List | Optional | Scale to height of the rom background. |
| `art_x` | Rom List | Mandatory | X position of game artwork. |
| `art_y` | Rom List | Mandatory | Y position of game artwork. |
| `art_max_w` | Rom List | Mandatory | Scale artwork image to width value. |
| `art_max_h` | Rom List | Mandatory | Scale artwork image to height value. |
| `art_text_x ` | Rom List | Optional | Display alias rom name at X position. If not set, the rom name is not displayed |
| `art_text_y` | Rom List | Optional | Display alias rom name at Y position. If not set, the rom name is not displayed |
| `text1_x` | Rom List | Mandatory | X position of th current System name. |
| `text1_y` | Rom List | Mandatory | Y position of the current System name. |
| `text1_alignment` | Rom List | Mandatory | Alignment of the current System name.  |
| `text2_x` | Rom List & Settings | Mandatory | X position of page counter in RomList and Settings. |
| `text2_y` | Rom List & Settings | Mandatory | Y position of page counter in RomList and Settings. |
| `text2_alignment` | Rom List & Settings | Mandatory | Alignment of page counter text in RomList and Settings. |
| `favorite_indicator` | Rom List | Mandatory | Icon for favorite game displayed at ART_X and ART_Y position. Depends on icon_scale value. |
| `favorite_indicator_w` | Rom List | Mandatory | scale favorite icon to width |
| `favorite_indicator_h` | Rom List | Mandatory | scale favorite icon to height |
| `settings_item_size` | Settings | Mandatory | Size of settings items. |
| `settings_title_size` | Settings | Mandatory | Size of settings title. |
| `settings_title_x` | Settings | Mandatory | X position of settings title. |
| `settings_title_y` | Settings | Mandatory | Y position of settings title. |
| `settings_title_alignement` | Settings | Mandatory | Setting title text alignment. |
| `settings_title_color` | Settings | Mandatory | Setting title text color. |
| `settings_item_value_x_offset` | Settings | Mandatory | X Offset of setting value added to settings_item_start_x. |
| `settings_item_value_text_alignement` | Settings | Mandatory | Setting value text alignment. |
| `settings_item_start_x` | Settings | Mandatory | X start position for settings items. |
| `settings_item_start_y` | Settings | Mandatory | Y start position for settings items. |
| `settings_item_step_y` | Settings | Mandatory | Vertical spacing between settings items. |
| `settings_item_per_page` | Settings | Mandatory | Items per settings page. |
| `is_grid` | System | Optional | Enables grid view when set to `on`. When set to 'on', the below parameters are used |
| `theme_grid_col_count` | System | Mandatory | Number of columns in grid mode. |
| `theme_grid_row_count` | System | Mandatory | Number of rows in grid mode. |
| `theme_grid_img_system_background` | System | Optional | Background image of the System view. If not set, background is set to solid black. |
| `theme_grid_text_system_font_path` | System | Mandatory | Font for grid labels. |
| `theme_grid_text_system_font_size` | System | Mandatory | Font size for grid labels. |
| `theme_grid_text_system_color` | System | Mandatory | Text color of grid labels. |
| `theme_grid_text_system_color_selected` | System | Mandatory | Text color for selected grid item. |
| `theme_grid_img_system_start_x` | System | Mandatory | Start grid item at X position. |
| `theme_grid_img_system_start_y` | System | Mandatory | Start grid item at Y position. |
| `theme_grid_img_system_increment_col` | System | Mandatory | Column spacing. |
| `theme_grid_img_system_increment_row` | System | Mandatory | Row spacing. |
| `theme_grid_img_system_bg` | System | Optional | Grid item background. If not set, no background for each system is used. |
| `theme_grid_img_system_bg_selected` | System | Optional | Selected grid item background. If not set, no background for each system is used. |
| `theme_grid_img_system_bg_w` | System | Optional | Scale grid item background to width value. |
| `theme_grid_img_system_bg_h` | System | Optional | Scale grid item background to height value. |
| `theme_grid_img_system_w` | System | Mandatory | Scale grid item system image (from [SYSTEM].path) to width value. |
| `theme_grid_img_system_h` | System | Mandatory | Scale grid item system image (from [SYSTEM].path) to height value.  |
| `theme_grid_img_system_x` | System | Mandatory | Grid item system image X offset inside (start_x + increment_col). |
| `theme_grid_img_system_y` | System | Mandatory | Grid item system image Y offset inside (start_y + increment_row). |
| `theme_grid_text_system_x` | System | Mandatory | Grid item system text X position inside (start_x + increment_col). |
| `theme_grid_text_system_y` | System | Mandatory | Grid item system text Y position inside (start_y + increment_row). |
| `section_grid_col_count` | System | Mandatory | Number of columns in section mode. |
| `section_grid_row_count` | System | Mandatory | Number of rows in section mode. |
| `section_grid_img_system_background` | System | Optional | Background image of the section view. If not set, background is set to solid black. |
| `section_grid_text_system_font_path` | System | Mandatory | Font for section labels. |
| `section_grid_text_system_font_size` | System | Mandatory | Font size for section labels. |
| `section_grid_text_system_color` | System | Mandatory | Text color of section labels. |
| `section_grid_text_system_color_selected` | System | Mandatory | Text color for selected section item. |
| `section_grid_img_system_start_x` | System | Mandatory | Start section item at X position. |
| `section_grid_img_system_start_y` | System | Mandatory | Start section item at Y position. |
| `section_grid_img_system_increment_col` | System | Mandatory | Column spacing. |
| `section_grid_img_system_increment_row` | System | Mandatory | Row spacing. |
| `section_grid_img_system_bg` | System | Optional | section item background. If not set, no background for each section is used. |
| `section_grid_img_system_bg_selected` | System | Optional | Selected section item background. If not set, no background for each section is used. |
| `section_grid_img_system_bg_w` | System | Optional | Scale section item background to width value. |
| `section_grid_img_system_bg_h` | System | Optional | Scale section item background to height value. |
| `section_grid_img_system_w` | System | Mandatory | Scale grid item section image (from [SECTION_sectionname].path) to width value. |
| `section_grid_img_system_h` | System | Mandatory | Scale grid item section image (from [SECTION_sectionname].path) to height value.  |
| `section_grid_img_system_x` | System | Mandatory | Grid item section image X offset inside (start_x + increment_col). |
| `section_grid_img_system_y` | System | Mandatory | Grid item section image Y offset inside (start_y + increment_row). |
| `section_grid_text_system_x` | System | Mandatory | Grid item section text X position inside (start_x + increment_col). |
| `section_grid_text_system_y` | System | Mandatory | Grid item section text Y position inside (start_y + increment_row). |