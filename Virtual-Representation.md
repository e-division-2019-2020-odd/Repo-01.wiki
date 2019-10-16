1) Ritul Shah (531) 
** Conveyor Belt** 

![](https://github.com/e-division-2019-2020-odd/Repo-01/blob/master/R1.jpg)


![](https://github.com/e-division-2019-2020-odd/Repo-01/blob/master/R2.jpg)

Dimensions:
1) Conveyor Belt : Thickness=50mm
                   Length=16cm

2) Cylindrical Base: Diameter= 4cm
                     Length=6cm
                     Thickness=4mm
3) DC Motor: Diameter=28.5 mm
              length (body only)=63mm                 
              Weight=300gms

Bill of Materials:

| Sl No. | Part Name | Material which the part is made up of | Description of the part | Quantity Required | Price |
| --- | --- | --- | --- | --- | --- |
| 1 | DC Geared Motor |           - | 12V 300rpm |       2 | 425/-  |
| 2 | Arduino Mega 2560 |         - | 5x5x5 cm |        1 | 781/- |
| 3 | IR Sensor |         - |   |         1 | 113/- |
| 4 | Conveyor Belt |  Denim Cloth |  16 cm |          1 | 150/- |
| 5 | Cylindrical Base | Acrylic Sheet | 4 cm Diameter |           2 | 50/- |


Program:
void setup() {
  // put your setup code here, to run once:
  pinMode(8,OUTPUT);
pinMode(9,OUTPUT);
  pinMode(10,OUTPUT);
pinMode(11,OUTPUT);


pinMode(6,INPUT);//configure PIN 10 as input
  Serial.begin(9600);//initiate communication

}

void loop() {
  // put your main code here, to run repeatedly:
 int IR_state = digitalRead(10);// read data on pin10

 Serial.println(IR_state);// print sensor state on serial monitor
if(IR_state == 1)
{

  digitalWrite(8,HIGH);
digitalWrite(9,LOW);
digitalWrite(10,HIGH);
digitalWrite(11,LOW);
//delay(1000);
}
else{
digitalWrite(11,HIGH);
digitalWrite(12,LOW);
digitalWrite(10,HIGH);
digitalWrite(11,LOW);
//delay(1000);
}
}