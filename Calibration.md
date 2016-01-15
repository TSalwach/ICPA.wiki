## For STM32F072 NUCLEO board
### Voltages and currents
It's done in main.c file:

    //transformers conversion factors 0,2,4 - current 1,3,5 - voltage)
    float FACTORS[6]={0.020, 0.211, 0.020, 0.211, 0.020, 0.211};
    //float FACTORS[6]={1, 1, 1, 1, 1, 1}; //for testing

This factor is multiplied with ADC value (+-2048).
It depends on transformers model and resistors used. 

You can compare it with multimeter readings (RMS) or use oscilloscope to compare measured peak to peak values and adjust.
To measure currents You need to connect some load and measure it. It should be resistive load. Use electric kettle or some other heating device. 

You can observe plots, but on first run it is sufficient to do it roughly - using multimeter and RMS values output in JSON object:

`"rms_cur0": 0.59,`
`"rms_vol0": 243.5,`

### Phase shift
Both transformers have phase shift. It doesn't affect RMS values, but it needs to be corrected to measure real power. We only see difference so we correct this as only current transformers have shift.

You should:

1. Uncomment zeros `{0,0,0,0,0,0};` 

2. Connect resistive load 

3. Observe plots 

![](https://github.com/TSalwach/ICPA/blob/master/screenshot/4.png)

4. For resistive load there will be difference where current and voltage plots crossing zero. You need zero them out. Find them out from the chart (or JSON) - how many samples are in between.

     //voltage to current phase offsets (in samples count between) - measured

     //int CT_PH[6]={0,0,0,0,0,0}; //for testing

     int CT_PH[6]={36,0,36,0,42,0};

If any of the CT_PH values is negative - like -40 for example (it shouldn't) you must set PH_OFS to 40.

`//equals minimum of CT_PH if there is one below 0`

`#define PH_OFS 0`

If anything is weird here double check transformers wires.

## For other boards
### Inputs sequence in DMA buffer
Omit this if You are using STM32F072 NUCLEO board. 
It is link between board pins and place in DMA buffer.
There is no other way than connecting every input to +3,3V and observe at which output You see result.

`//sequence of DMA channels for A0...A5 inputs`

`unsigned char DMA_SEQ[6]={1,2,3,4,0,5};`

### Different clock derivatives
All those need to be changed

    //power to energy conversion
    #define ENE_FACTOR ((0.32+AVG_PER*(0.04+0.0059)) / 3600000)
   
    //samples per second on all channels ~ 166ksmps - all those measured
    #define SAMPLES_PER_SECOND 27785
    #define DEFAULT_SAMPLES_50HZ 555
    #define DEFAULT_SAMPLES_50HZ_FLOAT 555.54
    
    //how many samples to collect roughly 2xDEFAULT_SAMPLES_50HZ
    #define SAMPLES 1120