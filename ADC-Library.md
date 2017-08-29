# ADC Library for PIC18F45K22

With this library you can use ADC module easly on pic18f45k22 microcontroller. Also you can use same algorithm to make library for other microcontroller.


# Features

  - Set IO pins automatically to use ADC
  - Use up to 28 channel for read analog values
  - Use just one function to read analog values

## Functions

- void ADCInitialize();
- void ADCSelectChannel(channel_t ch);
- void ADCStart();
- int ADCIsConversionDone();
- uint16_t ADCGetResult();
- uint16_t ADCGetConversion(channel_t ch);

Let's examine these functions.

## ADC Initialize

This function used before all of others in main function and it must called once. With this function you will make ready the ADC module.

```c
//Configuration codes

#define _XTAL_FREQ 4000000

#include <xc.h>
#include "adc.h"

void main() {
    ADCInitialize();
    
    while(1) {
        // User codes
    }
}
```

## ADC Select Channel

There are 28 ADC channel so, you must use this function to select the channel which you will use.

```c
void main(void) {
    ADCInitialize();

    while (1)
    {
        // For select channel you can write CH0 - CH27.
        ADCSelectChannel(CH11);
    }
}
```

## ADC Start

To start ADC conversion use this function.

***

Example:
```c
void main(void) {
    ADCInitialize();

    while (1)
    {
        // For select channel you can write CH0 - CH27.
        ADCSelectChannel(CH11);
        ADCStart();
    }
}
```

## ADC Is Conversion Done

To check ADC conversion use this function.

Example:
```c
void main(void) {
    ADCInitialize();

    while (1)
    {
        // For select channel you can write CH0 - CH27.
        ADCSelectChannel(CH11);
        ADCStart();
        while(ADCIsConversionDone());
    }
}
```
## ADC Get Result

After checking the ADC conversion is done, you can get result of conversion with this function. The return value will be between 0 to 1023 (10-bit).

Example:
```c
void main(void) {
    ADCInitialize();
    uint16_t result;

    while (1)
    {
        // For select channel you can write CH0 - CH27.
        ADCSelectChannel(CH11);
        ADCStart();
        while(ADCIsConversionDone());
        result = ADCGetResult();
    }
}
```
## ADC Get Conversion

With this function you can select channel, start conversion, check conversion and read the result. The return value will be between 0 to 1023 (10-bit).

Example:
```c
void main(void) {
    ADCInitialize();
    uint16_t result;

    while (1)
    {
        result = ADCGetConversion(CH11);
    }
}

***
