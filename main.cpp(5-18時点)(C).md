```main.c
#include "mbed.h"
#include "CAN.h"

Ticker ticker;
DigitalOut led1(LED1);
DigitalOut led2(LED2);
DigitalOut led3(LED3);

Serial keiki(p13,p14);
Serial pc(USBTX, USBRX);

CAN can_r(p9, p10);
CAN can_l(p30, p29);

DigitalIn power_pin(p21);

AnalogIn r_input(p19); //roll
AnalogIn l_input(p18); //pitch

DigitalIn r_drug(p20);
DigitalIn l_drug(p17);

static char r_data[20];
static char l_data[20];

static float r_neutral;
static float l_neutral;
static float r_max;
static float r_min;
static float l_max;
static float l_min;

static float right_deg;
static float left_deg;
static float right_elebon;
static float left_elebon;

void initialize(){
    r_neutral = r_max = r_min = r_input.read();
    l_neutral = l_max = l_min = l_input.read();
}

void processing(){
    float calced_right;
    float calced_left;
    
    float r_raw = r_input.read();
    float l_raw = l_input.read();
    //input値の校正用
    //r_raw = 1.0 - r_raw;
    //l_raw = 1.0 - l_raw;
    //生インプット値を校正値に変換
    if(r_max < r_raw)r_max = r_raw;
    if(r_min > r_raw)r_min = r_raw;
    
    if (r_neutral > r_raw){
        calced_right = (r_raw - r_min)/(r_neutral - r_min)/2; 
    }else if (r_neutral == r_raw){
        calced_right = 0.50;
    }else{
        calced_right = (r_raw - r_neutral)/(r_max - r_neutral)/2+0.5;
    }
    
    //生インプット値を校正値に変換
    if(l_max < l_raw)l_max = l_raw;
    if(l_min > l_raw)l_min = l_raw;
    
    if (l_neutral > l_raw){
        calced_left = 1-((l_raw - l_min)/(l_neutral - l_min)/2); 
    }else if (l_neutral == l_raw){
        calced_left = 0.50;
    }else{
        calced_left = 1-((l_raw - l_neutral)/(l_max - l_neutral)/2+0.5);
    }
    //操舵角に変換
    right_deg = 15*(calced_left - calced_right);
    left_deg = 15*(calced_left + calced_right - 1);
    //送信データ用に変換
    right_elebon = (right_deg + 15)/30;
    left_elebon = (left_deg + 15)/30;
    led2 = !led2;
}

void send(){
    processing();
    int r_drug_data = r_drug;
    snprintf(r_data, 63, "R%4.2f,%d", right_elebon, r_drug_data);
    can_r.write(CANMessage(1337, r_data, 7));
    int l_drug_data = l_drug;
    snprintf(l_data, 63, "L%4.2f,%d", left_elebon, l_drug_data);
    can_l.write(CANMessage(1337, l_data, 7));
    led3 = !led3;
}

int main(){
    initialize();
    ticker.attach(&send, 0.1);
    while(1){
        //pc.printf("%s\n\r%s\n\r", r_data, l_data);
        //keiki.printf("%s\n\r%s\n\r", r_data, l_data);
        led1 = !led1;
        wait(0.2);
    }
}

```