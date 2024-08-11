CAN Wrapper Module requires some peripherals to be enabled in order to work. In fact, you won't be able to compile your project without following the below steps.

The below instructions assume an L452RE microcontroller. But CAN Wrapper is compatible with any STM32 with at least one CAN and timer peripheral.

## Configuring CAN

You will need CAN set up in your STM32 project to use this module, otherwise it won't work.

To set up **CAN**:

1. Enable the CAN1 peripheral in your `.ioc` file under `Pinout & Configuration > Connectivity`.
2. Configure CAN1 as such:
   - In `NVIC Settings`, enable `RX0 interrupt`.
   - In `Parameter Settings`, set `Prescaler (for Time Quantum)` to `16`.
   - In `Parameter Settings`, set `Time Quanta in Bit Segment 1` to `5 Times`.
   - In `Parameter Settings`, set `Time Quanta in Bit Segment 2` to `4 Times`.

> ⚠️ Note: These Quanta settings are recommended for microcontrollers running at 80MHz to keep all subsystems synced. Should you decide to change your clock speed, you will need to modify these values accordingly.

3. Save & regenerate code.
4. Ensure `MX_CAN1_Init();` has been generated in `main.c`

## Configuring TIM16

CAN Wrapper requires a dedicated timer peripheral to work.

To set up **TIM16**:

1. Enable `TIM16` in your `.ioc`.
2. In `Parameter Settings`, configure your timer as such:
   - Set `Prescalar` to `80 - 1`.
   - Set `Counter Period` to `5000 - 1`.
3. Save & regenerate code.
4. Ensure `MX_TIM16_Init();` has been generated in `main.c`