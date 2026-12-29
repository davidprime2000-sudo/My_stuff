# My_stuff
## DSP_Procesado_de_señal
### Diseño de filtros FIR Y IIR
```matlab
%P1
%Ventanas
% Rectangular, Triangular, Hanning, Hamming, Blackman

%P2
%Calcula ancho de banda
fstop = 3.5e3;
fpass = 3e3;
fs = 8e3;
Apass = 0.1;
Astop = 40;
fc= 1/2*(fstop + fpass);

delta_pass = ((10^(Apass/20))-1)/((10^(Apass/20))+ 1);
delta_stop = 10^(-Astop/20);

dif_frec = fstop - fpass;
dif_frec_norm = dif_frec/fs;

%P3
%Estime el orden del filtro L para las diferentes ventanas y elija la
%requiera menor orden

%Hanning 4/L 3.11/L 44dB
L_hanning = 3.11/dif_frec_norm; %MENOR ORDEN HANNING

%Hamming 4/L 3.32/L 53dB
L_hamming = 3.32/dif_frec_norm;

%Blackman 6/L 5.56/L 74dB
L_blackman = 5.56/dif_frec_norm;

%%
%P4
%obtiene la respuesta en frecuencia
[Hham,w]=freqz(Num_Han,1);
%dibuja módulo y fase de la respuesta en frecuencia
figure
plot(w/2/pi*8000,20*log10(abs(Hham )))
xlabel('Frecuencia (Hz)')
ylabel('Módulo (dB)')
grid
figure
plot(w/2/pi*8000,unwrap(angle(Hham)))
xlabel('Frecuencia (Hz)')
ylabel('Fase (rad)')
grid
%%
%P5 
%Kaiser
%0rden 42 Coeficientes 43
%obtiene la respuesta en frecuencia
[Hham,w]=freqz(Num_Kaiser,1);
%dibuja módulo y fase de la respuesta en frecuencia
figure
plot(w/2/pi*8000,20*log10(abs(Hham )))
xlabel('Frecuencia (Hz)')
ylabel('Módulo (dB)')
grid

figure
plot(w/2/pi*8000,unwrap(angle(Hham)))
xlabel('Frecuencia (Hz)')
ylabel('Fase (rad)')
grid
%%
%P6


frecs = [0 3200 3300 4000]/(fs/2);
m = [1 1 0 0];

b = fir2(55,frecs,m);
[Hb,w]=freqz(b,1);
figure
plot(w/2/pi*8000,20*log10(abs(Hb)))
xlabel('Frecuencia (Hz)')
ylabel('Módulo (dB)')
grid

figure
plot(w/2/pi*8000,unwrap(angle(Hb)))
xlabel('Frecuencia (Hz)')
ylabel('Fase (rad)')
grid

%%
%P7
%Algoritmo Parks-McClellan
%
%obtiene la respuesta en frecuencia Coeficientes 36
[HEq,w]=freqz(Num_Equiripple,1);
%dibuja módulo y fase de la respuesta en frecuencia
figure
plot(w/2/pi*8000,20*log10(abs(HEq)))
xlabel('Frecuencia (Hz)')
ylabel('Módulo (dB)')
grid
figure
plot(w/2/pi*8000,unwrap(angle(HEq)))
xlabel('Frecuencia (Hz)')
ylabel('Fase (rad)')
grid

%%
%P8
figure
plot(w/2/pi*8000,20*log10(abs([Hham Hb HEq])));
legend('hanning','kaiser','Parks-MClellan')
xlabel('Frecuencia (Hz)')
ylabel('Módulo (dB)')
grid

%P9
% Ventana fija 52 coeficientes
% Ventana kaiser 43 coeficientes
% Respuesta en frecuencia arbitraria 56 coeficientes
% Parks-McClellan - Equiripple 36 coeficientes
%
% El mejor para nosotros es Kaiser

%%
%P10
% buscar el valor máximo de los coeficientes para ver el número de bits
%enteros que necesitamos, en este caso un bit entero que será además
%el bit de signo. Tendremos que variar el número de bits
%fraccionarios hasta obtener la respuesta en frecuencia deseada

Coef_max=max(abs(Num_Equiripple));

% cuantificar los coeficientes en punto fijo.
q1=quantizer('fixed','round','saturate',[5 4]);
q2=quantizer('fixed','round','saturate',[6 5]);
q3=quantizer('fixed','round','saturate',[7 6]);
q4=quantizer('fixed','round','saturate',[8 7]);
q5=quantizer('fixed','round','saturate',[9 8]);
Num_q1=quantize(q1,Num_Equiripple);
Num_q2=quantize(q2,Num_Equiripple);
Num_q3=quantize(q3,Num_Equiripple);
Num_q4=quantize(q4,Num_Equiripple);
Num_q5=quantize(q5,Num_Equiripple);
[HNum,w]=freqz(Num_Equiripple,1);
[Hq1,w]=freqz(Num_q1,1);
[Hq2,w]=freqz(Num_q2,1);
[Hq3,w]=freqz(Num_q3,1);
[Hq4,w]=freqz(Num_q4,1);
[Hq5,w]=freqz(Num_q5,1);

figure
plot(w/2/pi*8000,20*log10(abs([HNum Hq1 Hq2 Hq3 Hq4 Hq5])))
legend('precisión infinita','5 bits','6 bits','7 bits','8 bits','9 bits')
xlabel('Frecuencia (Hz)')
ylabel('Módulo (dB)')

figure
plot(w/2/pi*8000,unwrap(angle([HNum Hq1 Hq2 Hq3 Hq4 Hq5])))
legend('precisión infinita','5 bits','6 bits','7 bits','8 bits','9bits')
xlabel('Frecuencia (Hz)')
ylabel('Fase (rad)')

%%
%P12
%Estime los recursos  que se necesitan para su implementación directa:
%numero de sumadores, numero de productos y numero de registros

%Sumadores = 36 -1 = 35
%Multiplicadores = 36
%Registros = 36
```
### Diseño de transmisor y receptor
```matlab
fbit=50e3; % Velocidad de la tx/rx 50kbps
Tbit=1/fbit;
fsim=fbit/2;
Tsim=1/fsim;
fc=1e6; % Portadora
fs=2.5e6; % Tasa de muestra del modulador
Ts=1/fs;
L=fs/fsim; % Factor de interpolacion
rxfase=0;
offset=0;

%P21
%En primer lugar, comenzamos con fs = 2.5 MHz. T
% Tras el filtro RRC tenemos 2xfs, después del mediabanda 4xfs y
% por último, tras el CIC, tenemos 100xfs.

%% P22 RCC
hcos = rcosdesign(0.35,3*2,2);

%P23
N = length(se_re_i);

figure
plot((0:N-1)*(fs/N),abs(fft(se_re_i)));
frecuencias = (0:N-1)*(fs/N);

fft_magnitud = abs(fft(se_re_i));      % Magnitud normalizada

% Tomar sólo la mitad positiva del espectro
half_idx = ceil(N / 2);                   % Índice para la mitad
frecuencias_positive = frecuencias(1:half_idx);
fft_magnitud_positive = fft_magnitud(1:half_idx);

% Determinación del ancho de banda (-3 dB)
threshold = max(fft_magnitud_positive) / sqrt(2);  % Umbral de -3 dB
valid_indices = find(fft_magnitud_positive > threshold);
bandwidth_max = frecuencias_positive(max(valid_indices)) - frecuencias_positive(min(valid_indices));

%El ancho de banda máximo es 1.2445e6

%% P24 
N_rrci = length(rrc_i);

figure
plot((0:N_rrci-1)*(fs/N),abs(fft(rrc_i)));

fft_magnitud = abs(fft(rrc_i));      % Magnitud normalizada

% Tomar sólo la mitad positiva del espectro
half_idx = ceil(N / 2);                   % Índice para la mitad
frecuencias_positive = frecuencias(1:half_idx);
fft_magnitud_positive = fft_magnitud(1:half_idx);

% Determinación del ancho de banda (-3 dB)
%threshold = max(fft_magnitud_positive) / sqrt(2); 
threshold = 0;
valid_indices = find(fft_magnitud_positive > threshold);
bandwidth_max = frecuencias_positive(max(valid_indices)) - frecuencias_positive(min(valid_indices));
%..........
%........
%El ancho de banda es 2.5e6

%% P25

figure
t = (0:N_rrci-1) / fs;
plot(t,rrc_i)
xlabel('Tiempo (s)');
ylabel('Amplitud');
title('Representación de rrc_i en el dominio del tiempo');
grid on;
%..........
%........
%..............

%%P26
%Un filtro RRC se implementa polifásicamente dividiendo sus coeficientes según
% el factor de interpolación. En este caso, el factor de interpolación 𝐿
% L=2. Esto permite dividir los coeficientes del filtro en dos fases.
%Al tener 13 coeficientes el filtro, cada fase maneja 7.
%
% Multiplicadores = 7*2 = 14
% Sumas = 6 * 2 = 12
% Retardos = 6 * 2 = 12

%Si tenemos en cuenta la fase imaginaria, el coste sería doble.



%% P27
%FILTRO MB

BW = (1+0.35)/8;
fpass = BW*100e3;
%fstop = 33.417 Hz
%lambda_pass = 0,001398
%lambda_stop = 0,003162
%h_mb de orden 19 coeficientes

%%P28
figure,
plot((0:length(h_mb)-1)*(fs/N),abs(fft(h_mb)))
xlabel('Frecuencia (f)');
ylabel('Amplitud');
grid on;

% Representación de la respuesta al impulso
figure;
stem(0:length(h_mb)-1, h_mb, 'filled');   
xlabel('Índice de muestra');
ylabel('Amplitud');
title('Respuesta al impulso del filtro media banda');
grid on;
%% P29

g_mb = 4;

%P30

rrc_i_upsampled = upsample(rrc_i,2);
figure,
plot((0:length(rrc_i_upsampled)-1)*(fs/length(mb_i)),abs(fft(rrc_i_upsampled)))
xlabel('Frecuencia (f)');
ylabel('Amplitud');
grid on;


figure,
plot((0:length(mb_i)-1)*(fs/length(mb_i)),abs(fft(mb_i)))
xlabel('Frecuencia (f)');
ylabel('Amplitud');
grid on;

fft_magnitud = abs(fft(mb_i));      % Magnitud normalizada
frecuencias = (0:length(mb_i)-1)*(fs/length(mb_i));
% Tomar sólo la mitad positiva del espectro
half_idx = ceil(length(mb_i) / 2);                   % Índice para la mitad
frecuencias_positive = frecuencias(1:half_idx);
fft_magnitud_positive = fft_magnitud(1:half_idx);

% Determinación del ancho de banda (-3 dB)
%threshold = max(fft_magnitud_positive) / sqrt(2); 
threshold = 0;
valid_indices = find(fft_magnitud_positive > threshold);
bandwidth_max_mb = frecuencias_positive(max(valid_indices)) - frecuencias_positive(min(valid_indices));

%% P31

N = length(mb_i);
figure,
t = (0:N-1) / fs;
plot(t,mb_i)
xlabel('Tiempo (s)');
ylabel('Amplitud');
title('Representación de mb_i en el dominio del tiempo');

%P32
%.........
%..............
%..........
%............

%% FILTRO CIC

%P33
g_cici = 1/25;

%P34
figure,
plot((0:length(response_CIC)-1)*(fs/length(response_CIC)),abs(fft(response_CIC)))
xlabel('Frecuencia (f)');
ylabel('Amplitud');
grid on;

%% P35
figure,
plot((0:length(cic_i)-1)*(fs/length(cic_i)),abs(fft(cic_i)))
xlabel('Frecuencia (f)');
ylabel('Amplitud');
grid on;

fft_magnitud = abs(fft(cic_i));      % Magnitud normalizada
frecuencias = (0:length(cic_i)-1)*(fs/length(cic_i));
% Tomar sólo la mitad positiva del espectro
half_idx = ceil(length(cic_i) / 2);                   % Índice para la mitad
frecuencias_positive = frecuencias(1:half_idx);
fft_magnitud_positive = fft_magnitud(1:half_idx);

% Determinación del ancho de banda (-3 dB)
%threshold = max(fft_magnitud_positive) / sqrt(2); 
threshold = 0;
valid_indices = find(fft_magnitud_positive > threshold);
bandwidth_max_cic = frecuencias_positive(max(valid_indices)) - frecuencias_positive(min(valid_indices));

%El ancho de banda es 1.2500e+6
%P36
N = length(cic_i);
figure,
t = (0:N-1) / fs;
plot(t,cic_i)
xlabel('Tiempo (s)');
ylabel('Amplitud');
title('Representación de mb_i en el dominio del tiempo');

%P37
%............
%.............
%.........

%% P38
figure,
plot((0:length(squeeze(senyal_trx))-1)*(fs/length(squeeze(senyal_trx))),abs(fft(squeeze(senyal_trx))))
xlabel('Frecuencia (f)');
ylabel('Amplitud');
grid on;

%P39

figure,
t = (0:length(squeeze(senyal_trx))-1) / fs;
plot(t,(squeeze(senyal_trx)))
xlabel('Tiempo (s)');
ylabel('Amplitud');
title('Representación de senyal_trx en el dominio del tiempo');


%P40


%% RECEPTOR
%

%CIC_DIEZMADOR

%P41
%................
%........
%....

%P42
g_cicd = 1/(25^2);

%P43
figure,
plot((0:length(squeeze(cic_d.signals.values))-1)*(fs/length(squeeze(cic_d.signals.values))),abs(fft(squeeze(cic_d.signals.values))))
xlabel('Frecuencia (f)');
ylabel('Amplitud');
grid on;

fft_magnitud = abs(fft(squeeze(cic_d.signals.values)));      % Magnitud normalizada
frecuencias = (0:length(squeeze(cic_d.signals.values))-1)*(fs/length(squeeze(cic_d.signals.values)));
% Tomar sólo la mitad positiva del espectro
half_idx = ceil(length(squeeze(cic_d.signals.values)) / 2);                   % Índice para la mitad
frecuencias_positive = frecuencias(1:half_idx);
fft_magnitud_positive = fft_magnitud(1:half_idx);

% Determinación del ancho de banda (-3 dB)
%threshold = max(fft_magnitud_positive) / sqrt(2); 
threshold = 0;
valid_indices = find(fft_magnitud_positive > threshold);
bandwidth_max_cicd = frecuencias_positive(max(valid_indices)) - frecuencias_positive(min(valid_indices));
%% P44

N = length(squeeze(cic_d.signals.values));
figure,
t = (0:N-1) / fs;
plot(t,squeeze(cic_d.signals.values))
xlabel('Tiempo (s)');
ylabel('Amplitud');
title('Representación de cic_d en el dominio del tiempo');

%% FILTRO MEDIA BANDA EN EL RECEPTOR

%Mismos coeficientes que en el transmisor

%P45
figure,
plot((0:length(squeeze(mb_d.signals.values))-1)*(fs/length(squeeze(mb_d.signals.values))),abs(fft(squeeze(mb_d.signals.values))))
xlabel('Frecuencia (f)');
ylabel('Amplitud');
grid on;

%P46
N = length(squeeze(mb_d.signals.values));
figure,
t = (0:N-1) / fs;
plot(t,squeeze(mb_d.signals.values))
xlabel('Tiempo (s)');
ylabel('Amplitud');
title('Representación de mb_d en el dominio del tiempo');

%% FILTRO RRC

%Mismo valor que en el transmisor

%P47
figure,
plot((0:length(squeeze(rrc_d.signals.values))-1)*(fs/length(squeeze(rrc_d.signals.values))),abs(fft(squeeze(rrc_d.signals.values))))
xlabel('Frecuencia (f)');
ylabel('Amplitud');
grid on;

%P48
N = length(squeeze(rrc_d.signals.values));
figure,
t = (0:N-1) / fs;
plot(t,squeeze(rrc_d.signals.values))
xlabel('Tiempo (s)');
ylabel('Amplitud');
title('Representación de rrc_d en el dominio del tiempo');

%% SISTEMA COMPLETO

%P49

%Conectar el transmisor al receptor y visualizar el diagrama de scattering.
%% CONCLUSIONES
%P50
```
## Arduino_robot
```cpp
#include <Arduino.h>
#include <HardwareSerial.h>
#include <avr/interrupt.h>
#include <string.h>
#include <Wire.h>
extern HardwareSerial Serial;

#define CYCLE 5000         // Ciclo de 20ms
//#define AV_FULL_IZD   // 1.8ms --> Adelante a full
//#define AV_FULL_DER     // 1.2ms --> 
int cnt;
uint8_t outbuf[6]; //arraytostorearduinooutput
void handler(){
  outbuf[cnt]= Wire.read();
}
void setup()
{
    delay(1);
    Wire.beginTransmission(0xF6); //deviceaddress
    Wire.write(0xF0); //1stinitialisationregister
    Wire.write(0x55); //1stinitialisationvalue
    Wire.endTransmission();
    delay(1);
    Wire.beginTransmission(0xF6);
    Wire.write(0xFB); //2ndinitialisationregister
    Wire.write(0x00); //2ndinitialisationvalue
    Wire.endTransmission();
    delay(1);
    //sendthecryptokey(zeros),in3blocksof6,6&4.
    Wire.beginTransmission(0xF6);
    Wire.write(0xF0); //cryptokeycommandregister
    Wire.write(0xAA); //sendscryptoenablenotice
    Wire.endTransmission();
    delay(1);
    Wire.beginTransmission(0xF6);
    Wire.write(0x40); //cryptokeydataaddress
    for(cnt=0;cnt<6;cnt++){
      Wire.write(0x00); //sends1stkeyblock(zeros)
    }
    Wire.endTransmission();
    Wire.beginTransmission(0xF6);
    Wire.write(0x40); //sendsmemoryaddress
    for(cnt=6;cnt<12;cnt++){
      Wire.write(0x00); //sends2ndkeyblock(zeros)
    }
    Wire.endTransmission();
    Wire.beginTransmission(0xF6);
    Wire.write(0x40); //sendsmemoryaddress
    for(cnt=12;cnt<16;cnt++){
      Wire.write(0x00); //sends3rdkeyblock(zeros)
    }
    Wire.endTransmission();
    delay(1);
    //enddeviceinit
    
    
    
}

ISR(TIMER3_COMPA_vect){    //Rutina de atenciÃ³n a la 
    digitalWrite(16,LOW);  //interrupciÃ³n. Timer3 A
}
ISR(TIMER3_COMPB_vect){    //Rutina de atenciÃ³n a la 
    digitalWrite(16,HIGH); //interrupciÃ³n. Timer3 B
    TCNT3  = 0;
}
ISR(TIMER4_COMPA_vect){    //Rutina de atenciÃ³n a la 
    digitalWrite(7,LOW);  //interrupciÃ³n. Timer4 A
}
ISR(TIMER4_COMPB_vect){    //Rutina de atenciÃ³n a la 
    digitalWrite(7,HIGH); //interrupciÃ³n. Timer4 B
    TCNT4  = 0;
}

void loop(){

   
  int cnt=0;
  cnt=0;
  Wire.beginTransmission(0x42);
  Wire.write(0x00);
  Wire.endTransmission();
  Wire.requestFrom(0x42,6);//requestdatafromnunchuck
  while(Wire.available())
  {
    Wire.onReceive(handler);//receivebyteasaninteger
    cnt++;
  }

    pinMode(16, OUTPUT);   //motor 1
    cli();
    pinMode(7,OUTPUT);     //motor 2
    cli();                 //Inab. Interr
 

    // Timer 3. Rueda IZDA

    int AV_FULL_IZD;
    int AV_FULL_DER;

    if(outbuf != 0){
      AV_FULL_IZD = 450;
      AV_FULL_DER = 300;
    }

    TCCR3A = 0;     //Reset TCCR3A. WGM31=WGM30=0
    TCCR3B = 0;     //Reset TCCR3B. WGM32=0
    TCNT3  = 0;     //Timer/Counter Register

    OCR3A = AV_FULL_IZD;  //Output A Compare Register
    OCR3B = CYCLE;        //Output B Compare Register.

    // Clk/64 (Prescaling 3). CS31 = CS30 = 1
    TCCR3B |= (1<<CS31)|(1<<CS30);   
                                     
    //Timer3 Interr. Mask Reg. Enable compare A&B 
    //Match interrupt (OCR3A&OCR3B). OCIE3A=OCR3B=1
    TIMSK3 |= (1<<OCIE3A)|(1<<OCIE3B);        


    // Timer 4. Rueda DRCA

    TCCR4A = 0;     //Reset TCCR3A. WGM31=WGM30=0
    TCCR4B = 0;     //Reset TCCR3B. WGM32=0
    TCNT4  = 0;     //Timer/Counter Register

    OCR4A = AV_FULL_DER;  //Output A Compare Register
    OCR4B = CYCLE;        //Output B Compare Register.

    // Clk/64 (Prescaling 3). CS41 = CS40 = 1
    TCCR4B |= (1<<CS31)|(1<<CS30);   
                                     
    //Timer4 Interr. Mask Reg. Enable compare A&B 
    //Match interrupt (OCR4A&OCR4B). OCIE4A=OCR4B=1
    TIMSK4 |= (1<<OCIE4A)|(1<<OCIE4B);        

    sei();         //Hab interrupts.
  
}
```
## PCB_STM32F746ZG
https://github.com/user-attachments/assets/75a99071-52c2-4491-b9d5-b86a6104b9d2

## Practica_RTOS
```c
#include "pract1_rtos.h"

INT8U error;
volatile int * red_LED_ptr = (int *) RED_LEDS_BASE;
volatile int * green_LED_ptr = (int *) GREEN_LEDS_BASE;
volatile int * HEX3_HEX0_ptr = (int *) HEX3_HEX0_BASE;
volatile int * HEX7_HEX4_ptr = (int *) HEX7_HEX4_BASE;
volatile int * KEY_ptr = (int *) PUSHBUTTONS_BASE;
volatile int * SW_switch_ptr = (int *) SWITCHES_BASE;
volatile char * LCD_display_ptr = (int *) CHAR_LCD_BASE;
volatile short * pixel_buffer = (int *) SRAM_BASE;
volatile char * character_buffer = (int *) MTL_CHAR_BUFFER_AVALON_CHAR_BUFFER_SLAVE_BASE;
volatile int * keyboard_ptr = (int *) PS2_KEY_BASE;


/* The main function creates two task and starts multi-tasking */
int main(void)
{
  App_Init();
  UCOS_Utilities();

  OSTaskCreateExt(task1,
                  NULL,
                  (void *)&task1_stk[TASK_STACKSIZE-1], //dir pila
                  TASK1_PRIORITY,
                  TASK1_PRIORITY,
                  task1_stk,
                  TASK_STACKSIZE,
                  NULL,
                  0);
              
               
  OSTaskCreateExt(task2,
                  NULL,
                  (void *)&task2_stk[TASK_STACKSIZE-1],
                  TASK2_PRIORITY,
                  TASK2_PRIORITY,
                  task2_stk,
                  TASK_STACKSIZE,
                  NULL,
                  0);
  OSTaskCreateExt(task3,
                    NULL,
                    (void *)&task3_stk[TASK_STACKSIZE-1],
                    TASK3_PRIORITY,
                    TASK3_PRIORITY,
                    task3_stk,
                    TASK_STACKSIZE,
                    NULL,
                    0);
  OSTaskCreateExt(task4,
                    NULL,
                    (void *)&task4_stk[TASK_STACKSIZE-1],
                    TASK4_PRIORITY,
                    TASK4_PRIORITY,
                    task4_stk,
                    TASK_STACKSIZE,
                    NULL,
                    0);

  error = OSTaskCreateExt(TaskBurt,
                      NULL,
                      (void *)&task5_stk[TASK_STACKSIZE-1],
					  TASK5_PRIORITY,
					  TASK5_PRIORITY,
                      task5_stk,
                      TASK_STACKSIZE,
                      NULL,
                      0);

  alt_ucosii_check_return_code(error);

  error = OSTaskCreateExt(TaskHomer,
                      NULL,
                      (void *)&task6_stk[TASK_STACKSIZE-1],
					  TASK6_PRIORITY,
					  TASK6_PRIORITY,
                      task6_stk,
                      TASK_STACKSIZE,
                      NULL,
                      0);
  alt_ucosii_check_return_code(error);

  OSTaskCreateExt(TaskSW,
		  	  	  	  NULL,
					  (void *)&task7_stk[TASK_STACKSIZE-1],
					  TASK7_PRIORITY,
					  TASK7_PRIORITY,
                      task7_stk,
                      TASK_STACKSIZE,
                      NULL,
                      0);


  OSStart();
```
