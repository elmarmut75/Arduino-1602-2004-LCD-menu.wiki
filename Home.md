Welcome to the Arduino-1602-2004-LCD-menu wiki!

# Menu initialization

Menu MyMenu; //Define new instance MyMenu class

MyMenu.begin(LCD_object, PROGMEM_text_table, refresh_time_[ms], sleep_time [s], off_time[min] (255=off), display_columns, display_rows, date_DMY [1: date format DD.MM.YY, 0: date format MM.DD.YY, default is DD.MM.YY, max_events (0..50)])
MyMenu.begin(lcd, tt, 500, 30, 5, 16, 2, 1, 0);