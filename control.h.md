```control.h
#ifndef CONTROL_H
#define CONTROL_H

class Control{
private:
    float r_neutral;
    float l_neutral;
    float r_max;
    float r_min;
    float l_max;
    float l_min;
    float right_deg;
    float left_deg;
    float right_elebon;
    float left_elebon;
    
    int r_drug;
    int l_drug;
public:
    char r_data[20];
    char l_data[20];
    
    Control(void);
    void init(float, float);
    void calc(float, float, int, int);
    void set_data(void);
};
#endif
```