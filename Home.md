Welcome to the Arduino-1602-2004-LCD-menu wiki!

# Menu initialization

### Define new instance MyMenu class
`Menu MyMenu;`
### Menu object initialization
`//MyMenu.begin(LCD_object, PROGMEM_text_table, refresh_time_[ms], sleep_time [s], off_time[min.] (255=off), LCD_columns, LCD_rows, date_format [1:DD.MM.YY, 0:MM.DD.YY], max_events [0..50])`

`MyMenu.begin(lcd, tt, 500, 30, 5, 16, 2, 1, 0);`