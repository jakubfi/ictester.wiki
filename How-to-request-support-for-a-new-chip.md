If you want the tester to support a new IC, here are some basic guidelines to help you with the request, and developers with organizing their work:

1. If you have the knowledge required, verify first if the chip can be supported by the hardware at all. Hard requirements are:
   * devices up to **24 pins**,
   * **single 5V supply**,
   * **GND and VCC pins in positions allowed** by the device (consult [the schematic](https://github.com/jakubfi/ictester/blob/master/doc/ictester.pdf)).
2. If the chip cannot be handled with current hardware, support won't be added. You may however request a new feature to be added to the hardware for that particular chip to be supported, but don't get your hopes too high.
3. If current hardware is enough for the chip to be supported, open an issue (**one per each IC** you want to add support for) with the following information:
   * IC model and manufacturer in the issue title
   * Any additional info in the issue description (IC type, family, etc.)
   * Attach or link PDF datasheet.
   * Let us know if you are willing to provide a sample for development purposes.