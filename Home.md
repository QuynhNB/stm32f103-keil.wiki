Welcome to the stm32f103-keil wiki!
- Here I list some issue that I have to face while working with STM32F103C8T6 use the projects in this repository.

1. USE_STDPERIPH_DRIVER
compiling system_stm32f10x.c...
compiling stm32f10x_gpio.c...
C:\Keil_v5\ARM\PACK\Keil\STM32F1xx_DFP\1.0.4\Device\StdPeriph_Driver\src\stm32f10x_gpio.c(111): warning:  #223-D: function "assert_param" declared implicitly
    assert_param(IS_GPIO_ALL_PERIPH(GPIOx));
C:\Keil_v5\ARM\PACK\Keil\STM32F1xx_DFP\1.0.4\Device\StdPeriph_Driver\src\stm32f10x_gpio.c(178): warning:  #223-D: function "assert_param" declared implicitly
    assert_param(IS_GPIO_ALL_PERIPH(GPIOx));
C:\Keil_v5\ARM\PACK\Keil\STM32F1xx_DFP\1.0.4\Device\StdPeriph_Driver\src\stm32f10x_gpio.c(286): warning:  #223-D: function "assert_param" declared implicitly
    assert_param(IS_GPIO_ALL_PERIPH(GPIOx));
C:\Keil_v5\ARM\PACK\Keil\STM32F1xx_DFP\1.0.4\Device\StdPeriph_Driver\src\stm32f10x_gpio.c(308): warning:  #223-D: function "assert_param" declared implicitly
    assert_param(IS_GPIO_ALL_PERIPH(GPIOx));
C:\Keil_v5\ARM\PACK\Keil\STM32F1xx_DFP\1.0.4\Device\StdPeriph_Driver\src\stm32f10x_gpio.c(324): warning:  #223-D: function "assert_param" declared implicitly
...

===> Fix by define the macro USE_STDPERIPH_DRIVER in Keil -> Options for Targets -> C/C++ -> define