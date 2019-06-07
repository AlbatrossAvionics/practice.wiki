```control.cpp
#include <stdio.h>
#include "control.h"

Control::Control(void){
}

void Control::init(float r_input, float l_input){
    r_neutral = r_max = r_min = r_input;
    //Lにreverseをかける
    l_neutral = l_max = l_min = 1 - l_input;
}

void Control::calc(float r_input, float l_input, int r_drug, int l_drug){
    float calced_right;
    float calced_left;
    
    float r_raw = r_input;
    float l_raw = l_input;
    //input値のreverse用
    //r_raw = 1.0 - r_raw;
    l_raw = 1.0 - l_raw;
    
    //Rを校正値に変換
    if(r_max < r_raw)r_max = r_raw;
    if(r_min > r_raw)r_min = r_raw;
    
    if (r_neutral > r_raw){
        calced_right = (r_raw - r_min)/(r_neutral - r_min)/2; 
    }else if (r_neutral == r_raw){
        calced_right = 0.50;
    }else{
        calced_right = (r_raw - r_neutral)/(r_max - r_neutral)/2+0.5;
    }
    
    //Lを校正値に変換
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
    
    r_drug = r_drug;
    l_drug = l_drug;
}

void Control::set_data(void){
    snprintf(r_data, 20, "L%4.2f,%d", right_elebon, r_drug);
    snprintf(l_data, 20, "L%4.2f,%d", left_elebon, l_drug);
}
```