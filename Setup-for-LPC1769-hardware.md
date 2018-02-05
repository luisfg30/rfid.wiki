First of all THANK YOU for this great module!

In order to get this library working on my custom hardware I had to make the following adaptations:

1. Setup the ChipSelect port/pin according my hardware.

2. Remove every SSP Init - Enable - Disable code in functions PCD_WriteRegister, PCD_WriteNRegister, PCD_ReadNRegister and PCD_ReadRegister because it conflicted with other SPI chip addressing in my software.

3. Put a Board_LED_Toggle inside PCD_CommunicateWithPICC() function to actively show scanning.

		if (i % 100 == 0) {
			Board_LED_Toggle(LED);
		}

4. Remove the _resetPowerDownPin code because in my situation the chip's reset pin is connected to the reset out of the main microcontroller.

5. Delete the SysTick_Init() and delay_ms(50) code in order to get it running within FreeRTOS.
Instead I added a dirty loop. Delay to be moved to higher level in the firmware in combination with PCD_Reset() and PCD_WaitForPowerDownBitCleared().

	`for (i = 2; i > 0; i--) {`
		`for (j = 2000000; j > 0; j--) {`
		`}`
	`}`

