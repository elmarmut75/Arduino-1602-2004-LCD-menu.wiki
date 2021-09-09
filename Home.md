Welcome to the Arduino-1602-2004-LCD-menu wiki!

# Menu basic usage

### Define new instance MyMenu class
`Menu MyMenu;`
### Menu object initialization
> MyMenu.begin(LCD_object, PROGMEM_text_table, refresh_time_[ms], sleep_time [s], off_time[min.] (255=off), LCD_columns, LCD_rows, date_format [1:DD.MM.YY, 0:MM.DD.YY], max_events [0..50])

`MyMenu.begin(lcd, tt, 500, 30, 5, 16, 2, 1, 0);`

### Define type of menu control
> MyMenu.key_input(input_type[0:binary, 1:analog], analog_pin, binary_pin_up, binary_pin_down, binary_pin_left, binary_pin_right)

`MyMenu.key_input(1, 1, 40, 160, 10, 250);` //analog keypad on A1 pin; up, down, left, right represents value on analog input pin when you press corresponding key on keypad [0-1024]

`MyMenu.key_input(0, 0, 3, 4, 5, 2);` //digital keypad pins 3 up, 4 down, 5 left, 2 right

`MyMenu.key_input(0, 0, 2, 3, 4, 4);` //rotary encoder pins 2 CLK, 3 DT, 4 SW
