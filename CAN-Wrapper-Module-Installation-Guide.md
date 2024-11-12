CAN Wrapper Module requires some peripherals to be enabled in order to work. In fact, you won't be able to compile your project without following the below steps.

The below instructions assume an L452RE microcontroller. But CAN Wrapper is compatible with any STM32 with at least one CAN and timer peripheral.

## Configuring CAN

To set up **CAN**:

1. Enable the CAN1 peripheral in your `.ioc` file under `Pinout & Configuration > Connectivity`.
2. Configure CAN1 as such:
   - In `NVIC Settings`, enable `RX0 interrupt`.
   - In `Parameter Settings`, set `Prescaler (for Time Quantum)` to `16`.
   - In `Parameter Settings`, set `Time Quanta in Bit Segment 1` to `5 Times`.
   - In `Parameter Settings`, set `Time Quanta in Bit Segment 2` to `4 Times`.

![image](https://github.com/user-attachments/assets/f9bc21c3-6a7f-4390-a143-29500600ab49)

> ⚠️ Note: These Quanta settings are recommended for microcontrollers running at 80MHz to keep all subsystems synced. Should you decide to change your clock speed, you will need to modify these values accordingly.

3. Save & regenerate code.
4. Ensure `MX_CAN1_Init();` has been generated in `main.c`

## Configuring TIM16

To set up **TIM16**:

1. Enable `TIM16` in your `.ioc`.
2. In `Parameter Settings`, configure your timer as such:
   - Set `Prescalar` to `80 - 1`.
   - Set `Counter Period` to `5000 - 1`.
3. Save & regenerate code.
4. Ensure `MX_TIM16_Init();` has been generated in `main.c`

![image](https://github.com/user-attachments/assets/72880c4b-6130-407c-8012-82d510a07b0f)
