```main.cpp
#include "mbed.h" 
#include "CAN.h"

#define PWM_MAX 2120
#define PWM_MIN 920
#define PWM_NEUTRAL 1520
 
#define DEBUG false
DigitalOut led1(LED1);
CAN can1(p30, p29);

Ticker ticker;

Serial pc(USBTX, USBRX);
static bool drug;
static double elebon;

CANMessage msg;

PwmOut elebon_servo(p23);
PwmOut drug_servo(p22);

#if DEBUG == true
void receive(void){
    if(pc.readable()){
        char data[4];
        for(int i = 0;;i++){
            char raw = pc.getc();
            if(raw == 'd'){
                break;
            }
            data[i] = raw;   
            pwm = atoi(data) ;
        }
        if(PWM_MIN<=pwm && PWM_MAX>=pwm){
            drug_servo.pulsewidth_us(pwm);    
            elebon_servo.pulsewidth_us(pwm);
        }
    }
}
#else
void receive(void){
    if(can1.read(msg)){
        led1 = !led1;
        char elebon_value[20];
        for(int i = 1; i < 5; i++) {
            elebon_value[i-1] = msg.data[i];
        }
        float raw_elebon = atof(elebon_value);
        int raw_drug = msg.data[6]-'0';
        
        if(raw_drug==1){
            drug = 1;
            drug_servo.pulsewidth_us(PWM_MAX);    
        }else{
            drug = 0;
            drug_servo.pulsewidth_us(PWM_MIN);
        }
        
        if(0.0<=raw_elebon && raw_elebon<=1.0){
            elebon = raw_elebon;
            elebon_servo.pulsewidth_us(PWM_MIN + (PWM_MAX - PWM_MIN)*elebon);
        }
    }
    pc.printf("D:%d E:%4.2f\n\r", drug, elebon);
}
#endif

int main(void){
    pc.printf("System started");
    drug_servo.pulsewidth_us(PWM_MIN);
    elebon_servo.pulsewidth_us(PWM_NEUTRAL);
    ticker.attach(&receive, 0.1);
    while(1){
        wait(0.2);
    }
}
