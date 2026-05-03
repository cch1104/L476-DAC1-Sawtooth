# L476-DAC1-Sawtooth
# 📊 STM32 DAC Waveform Generator (Timer Interrupt Driven)

## 📌 Overview
This project demonstrates how to use an STM32 microcontroller to generate an analog waveform using the **DAC (Digital-to-Analog Converter)**, driven by a **Timer interrupt**.

The system periodically updates the DAC output to produce a stepped analog signal (ramp waveform), which can be observed using an oscilloscope or ADC.

---

## ⚙️ Features
- ⏱ Timer-driven DAC update (TIM2 interrupt)
- 🔢 12-bit DAC resolution (0–4095)
- 📈 Ramp waveform generation (0 → 3.3V)
- 🔄 Continuous looping signal
- 🧠 Simple float-to-DAC mapping

---

## 🧱 Hardware Requirements
- STM32 board (e.g., NUCLEO-L476RG)
- Oscilloscope / Arduino (for signal observation)
- Jumper wires

---

## 🔌 Pin Configuration
| Function | Pin |
|--------|------|
| DAC Output | PA4 (DAC1_OUT1) |

---

## 🧠 System Architecture
    +-------------------+
    |     TIM2          |
    | (Interrupt Mode)  |
    +--------+----------+
             |
             v
    +-------------------+
    |  Callback Func    |
    | HAL_TIM_Period... |
    +--------+----------+
             |
             v
    +-------------------+
    |     DAC1          |
    | 12-bit Output     |
    +--------+----------+
             |
             v
       Analog Signal


---

## 🔁 How It Works

1. TIM2 is configured to generate periodic interrupts  
2. On each interrupt:
   - A floating-point variable `j` increases from `0.0 → 1.0`
   - It is scaled to DAC range:
     ```
     DACData = j × 4095
     ```
   - The value is written to DAC output  
3. When `j > 1.0`, it resets to 0 → creating a repeating ramp waveform  

---

## 📐 Timing Configuration

### TIM2 Settings:
- Prescaler: `3999`
- Period: `19`

👉 Interrupt Frequency:
f = Timer Clock / (Prescaler + 1) / (Period + 1)


This determines how fast the waveform updates.

---

## 📊 Output Signal

- Type: Ramp (Sawtooth-like)
- Range: 0V → 3.3V
- Resolution: 12-bit (4096 levels)

---

## 🚀 How to Run

1. Open project in STM32CubeIDE  
2. Build and flash to board  
3. Connect oscilloscope probe to:
   - PA4 (DAC output)
   - GND  
4. Observe waveform  

---

## 🔍 Key Code Snippet

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim){
    DACData = ((uint32_t)(j * DAC_RANGE));
    HAL_DAC_SetValue(&hdac1, DAC_CHANNEL_1, DAC_ALIGN_12B_R, DACData);

    j += 0.1;
    if(j > 1.0) j = 0.0;
}

⚠️ Limitations
Output is not smooth (step size = 0.1 → only 10 levels)
No DMA (CPU-driven update)
No waveform shaping (only ramp)

💡 Possible Improvements
🔄 Use DMA + Timer Trigger for smoother waveform
🎵 Generate sine / triangle wave
📺 Display waveform on LCD
📡 Send data to PC via UART
⚡ Increase resolution (smaller step size)
