* Generally, camelcase methods and variable names.
* Methods should start with a capital.

# For individual Boss patterns:
* Use Coroutines (IEnumerator blocks) to call BulletSpawner methods.
* Use InvokeRepeating on regular methods to send out bullets in fixed intervals.
* 50 seems like a good pool size.

> yield return new WaitForSeconds(0.5f); // waits 0.5 seconds

> b.ShootOne(angle, speed);
> * For angle: Q1 == 0 to 45 ; Q2 == 45 to 90; Q3 == 90 to 135; Q4 == 135 to 180/0
> * 4 - 8 seem like reasonable speeds.

> b.ShootOneSin(angle, speed, amplitude);
> * For angle: Q1 == 0 to 45 ; Q2 == 45 to 90; Q3 == 90 to 135; Q4 == 135 to 180/0
> * 4 - 8 seem like reasonable speeds.
> * Amplitude determines the intensity of the wave. 8 seems noticeable.