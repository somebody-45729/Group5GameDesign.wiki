| Class Name | Lead Dev |
| ------------- | ------------- |
| Playerstar  | J.P. Tucker |
| BossScript| Haley Kelly  |
| BulletSpawner | Kyunghoon Han |
| BulletScript  | Kyunghoon Han |
| SquareScript  | Haley Kelly |
| CircleScript | ... |
| TriangleScript  | ... |

## Playerstar
Class that dictates player's movement.
* **OnCollisionEnter2D(Collision2D hitBy) :** Detect collision when hit by boss or projectile
* **Update() :** Player movement; dash

## BossScript
Parent class for all Boss entities.
* **EyeTrackingPlayer() :** Track mouse movement with boss's pupil
* **FixedUpdate() :** Run EyeTrackingPlayer(); bossmovement

## BulletSpawner
Spawns bullets and shoots them.
* **Start() :** Instantiate bullet pool
* **ShootOne(float angle, float speed) :** Shoot a bullet from the pool in a straight line away from the boss
* **ShootOneSin(float angle, float speed, float amplitude) :** Shoot a bullet from the pool in a sin wave away from boss
* **LostLifeReset() :** Reset position of all bullets and re-queue them
* **FixedUpdate() :** Center on boss gameObject; if bullet has gone off screen, re-queue it and reset its position

## BulletScript
Class containing bullet attributes that are determined/edited by BulletSpawner
* **FixedUpdate() :** Update bullet position if shot

## SquareScript
Inherits from BossScript. Controls attack patterns for Square entity through coroutines.

## CircleScript
Inherits from BossScript. Controls attack patterns for Circle entity through coroutines.

## TriangleScript
Inherits from BossScript. Controls attack patterns for Triangle entity through coroutines.