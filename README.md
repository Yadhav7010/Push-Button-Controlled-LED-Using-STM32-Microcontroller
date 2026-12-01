
# Push-Button-Controlled-LED-Using-STM32-Microcontroller

## 1. Aim

To interface an external push button with an STM32 microcontroller and control the state of an LED based on the push-button input.

## 2. Apparatus Required

| S. No. | Component | Quantity |
|---|---|---|
| 1 | STM32 Development Board | 1 |
| 2 | Push Button | 1 |
| 3 | LED | 1 |
| 4 | 220–330 Ω Resistor | 1 |
| 5 | 10 kΩ Resistor | 1 |
| 6 | Breadboard | 1 |
| 7 | Jumper Wires | As required |
| 8 | USB Cable | 1 |

## 3. Theory

A push button is a digital input device used to provide manual input to a microcontroller.

The STM32 microcontroller reads the push-button state through a GPIO input pin and controls an LED connected to a GPIO output pin.

In this experiment, an active-LOW push button is connected to PC13, while the LED is connected to PA5.

- **Button Pressed:** GPIO input becomes LOW (0).
- **Button Released:** GPIO input becomes HIGH (1).
- **LED Operation:** The LED blinks while the button is pressed and turns OFF when released.

The STM32 HAL library is used to configure GPIO pins, read button states and control the LED.

## 4. Pin Configuration

| Component | STM32 Pin | Configuration |
|---|---|---|
| Push Button | PC13 | GPIO Input with Pull-up |
| LED (LD2) | PA5 | GPIO Output Push-Pull |
| Button GND | GND | Ground |
| LED GND | GND | Ground |

## 5. Algorithm

1. Start the program.
2. Initialize the HAL library and system clock (64 MHz).
3. Initialize the GPIO and UART peripherals.
4. Enable the clocks for GPIO Port A and Port C.
5. Configure PA5 as a digital output.
6. Configure PC13 as a digital input with internal pull-up.
7. Set the initial LED state to OFF.
8. Initialize the LED toggle timer and blink interval (200 ms).
9. Enter the infinite loop.
10. Read the push-button state using `HAL_GPIO_ReadPin()`.
11. If the button is pressed (active LOW):
    - Check whether the blink interval has elapsed.
    - Update the timer.
    - Toggle the LED using `HAL_GPIO_TogglePin()`.
12. If the button is released:
    - Turn OFF the LED using `HAL_GPIO_WritePin()`.
13. Repeat the process continuously.

## 6. Program

```c
/* USER CODE BEGIN Header */
/**
  ******************************************************************************
  * @file           : main.c
  * @brief          : Main program body (Blink LED only on button hold)
  ******************************************************************************
  */
/* USER CODE END Header */

#include "main.h"

/* Board Pin Fallbacks */
#ifndef B1_Pin
#define B1_Pin            GPIO_PIN_13
#define B1_GPIO_Port      GPIOC
#endif

#ifndef LD2_Pin
#define LD2_Pin           GPIO_PIN_5
#define LD2_GPIO_Port     GPIOA
#endif

UART_HandleTypeDef huart2;

void SystemClock_Config(void);
static void MX_GPIO_Init(void);
static void MX_USART2_UART_Init(void);

int main(void)
{
    HAL_Init();

    SystemClock_Config();

    MX_GPIO_Init();
    MX_USART2_UART_Init();

    uint32_t last_toggle_time = 0;
    const uint32_t blink_interval_ms = 200;

    while (1)
    {
        if (HAL_GPIO_ReadPin(B1_GPIO_Port, B1_Pin) == GPIO_PIN_RESET)
        {
            if (HAL_GetTick() - last_toggle_time >= blink_interval_ms)
            {
                last_toggle_time = HAL_GetTick();

                HAL_GPIO_TogglePin(LD2_GPIO_Port, LD2_Pin);
            }
        }
        else
        {
            HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_RESET);
        }
    }
}

/**
  * @brief System Clock Configuration for STM32G071xx
  */
void SystemClock_Config(void)
{
    RCC_OscInitTypeDef RCC_OscInitStruct = {0};
    RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

    HAL_PWREx_ControlVoltageScaling(PWR_REGULATOR_VOLTAGE_SCALE1);

    RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
    RCC_OscInitStruct.HSIState = RCC_HSI_ON;
    RCC_OscInitStruct.HSIDiv = RCC_HSI_DIV1;
    RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;

    RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
    RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSI;
    RCC_OscInitStruct.PLL.PLLM = RCC_PLLM_DIV1;
    RCC_OscInitStruct.PLL.PLLN = 8;
    RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV2;
    RCC_OscInitStruct.PLL.PLLR = RCC_PLLR_DIV2;

    if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
    {
        Error_Handler();
    }

    RCC_ClkInitStruct.ClockType =
        RCC_CLOCKTYPE_HCLK |
        RCC_CLOCKTYPE_SYSCLK |
        RCC_CLOCKTYPE_PCLK1;

    RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
    RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
    RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;

    if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_2) != HAL_OK)
    {
        Error_Handler();
    }
}

/**
  * @brief USART2 Initialization Function
  */
static void MX_USART2_UART_Init(void)
{
    huart2.Instance = USART2;
    huart2.Init.BaudRate = 115200;
    huart2.Init.WordLength = UART_WORDLENGTH_8B;
    huart2.Init.StopBits = UART_STOPBITS_1;
    huart2.Init.Parity = UART_PARITY_NONE;
    huart2.Init.Mode = UART_MODE_TX_RX;
    huart2.Init.HwFlowCtl = UART_HWCONTROL_NONE;
    huart2.Init.OverSampling = UART_OVERSAMPLING_16;
    huart2.Init.OneBitSampling = UART_ONE_BIT_SAMPLE_DISABLE;
    huart2.Init.ClockPrescaler = UART_PRESCALER_DIV1;
    huart2.AdvancedInit.AdvFeatureInit = UART_ADVFEATURE_NO_INIT;

    if (HAL_UART_Init(&huart2) != HAL_OK)
    {
        Error_Handler();
    }
}

/**
  * @brief GPIO Initialization Function
  */
static void MX_GPIO_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStruct = {0};

    __HAL_RCC_GPIOA_CLK_ENABLE();
    __HAL_RCC_GPIOC_CLK_ENABLE();

    HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_RESET);

    /* Configure LED pin PA5 */
    GPIO_InitStruct.Pin = LD2_Pin;
    GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;

    HAL_GPIO_Init(LD2_GPIO_Port, &GPIO_InitStruct);

    /* Configure Push Button pin PC13 */
    GPIO_InitStruct.Pin = B1_Pin;
    GPIO_InitStruct.Mode = GPIO_MODE_INPUT;
    GPIO_InitStruct.Pull = GPIO_PULLUP;

    HAL_GPIO_Init(B1_GPIO_Port, &GPIO_InitStruct);
}

/**
  * @brief Error Handler
  */
void Error_Handler(void)
{
    __disable_irq();

    while (1)
    {
    }
}

#ifdef USE_FULL_ASSERT
void assert_failed(uint8_t *file, uint32_t line)
{
}
#endif
```

## 7. Output

![Push Button Controlled LED Output](https://github.com/user-attachments/assets/16d98235-c479-49fe-b583-a643b0bcddda)

## 8. Working Principle

1. The STM32 continuously monitors the push-button input at PC13.
2. When the button is pressed, the input becomes LOW because of the active-LOW configuration.
3. The microcontroller checks the elapsed time using `HAL_GetTick()`.
4. Every 200 milliseconds, the LED connected to PA5 changes its state.
5. When the button is released, the LED is immediately turned OFF.

## 9. Result

The push button was successfully interfaced with the STM32 microcontroller. The LED connected to PA5 blinked at 200 ms intervals while the push button connected to PC13 was pressed and turned OFF when the button was released.

## 10. Applications

- Manual LED control systems
- Embedded system input interfacing
- Digital switching applications
- Industrial control panels
- User interface development
- Push-button-based automation systems

## 11. Technologies Used

- STM32 Microcontroller
- Embedded C
- STM32CubeIDE
- STM32 HAL Library
- GPIO Interfacing
- UART Communication
