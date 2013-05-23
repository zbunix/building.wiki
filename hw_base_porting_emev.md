bootload
====================================

android
====================================



kernel
===================================================

1. reg
---------------------------------------------
```
write: echo  "<reg>   <start_bit>  <width_bit>  <val>"  > /proc/reg
read : echo  "<reg>   <start_bit>  <width_bit>"         > /proc/reg
```

2. clock
---------------------------------------------



3. gpio
---------------------------------------------
```
write: echo  "gpio_index   <level> [cfg] [drv] [pull]"  > /proc/gpio
read : echo  "gpio_index"                               > /proc/gpio
```


4. iic
---------------------------------------------
```
write       : echo  "7bit_addr  <reg> <val>"  > /proc/iic
read 1xreg  : echo  "7bit_addr  <reg>"        > /proc/iic
read 255xreg: echo  "7bit_addr"               > /proc/iic
```



====================================================
arch/arm/mach-emxx/regrw.c

1. 包含头文件
  #include <mach/gpio.h>

2. 输出_把gpio引脚拉高拉低
```
gpio_direction_output(GPIO_P98, 0x0); //设置方向为输出
gpio_set_value(GPIO_P98, 0x1); //拉高
```

3. 输入_读管脚电平
```
static inline int gpio_direction_input(unsigned gpio)
static inline int gpio_get_value(unsigned gpio)
```

4. 中断_输入检测
```
static inline int gpio_to_irq(unsigned gpio)
```
