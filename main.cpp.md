```main.cpp
#include "mbed.h"
#include "CAN.h"
#include "control.h"

Ticker ticker;
DigitalOut led1(LED1);
DigitalOut led2(LED2);
DigitalOut led3(LED3);

Serial keiki(p13,p14);
Serial pc(USBTX, USBRX);

CAN can_r(p9, p10);
CAN can_l(p30, p29);
AnalogIn r_input(p19); //roll
AnalogIn l_input(p18); //pitch

DigitalIn r_drug(p20);
DigitalIn l_drug(p17);

Control control;

void send(){
    int r_drug_data = r_drug;
    int l_drug_data = l_drug;
    control.calc(r_input.read(), l_input.read(), r_drug, l_drug);
    control.set_data();
    can_r.write(CANMessage(1337, control.r_data, 7));
    can_l.write(CANMessage(1337, control.l_data, 7));
}

int main(){
    control.init(r_input.read(), l_input.read());
    ticker.attach(&send, 0.1);
    while(1){
        pc.printf("%s\n\r%s\n\r", control.r_data, control.l_data);
        //keiki.printf("%s\n\r%s\n\r", control.r_data, control.l_data);
        led1 = !led1;
        wait(0.2);
    }
}

```