## Point2D
2D Coordinate point
* x => (float)
* y => (float)

## Vector2D
2D Coordinate vector
* direction => (Point2D) : Directions of the vector on the coordinate system **Don't set directly**
* magnitude => (float) : Resultant of the directions **Dont'set directly**
## Circle
Circle Object
* center => (Point2D) : center of the circle on the coordinate system
* r => (float) : radius of the circle
## Object
Circular object with ;
* mass => (float)
* circle => (Circle)
* acceleration => (Vector2D)
* velocity => (Vector2D)
* friction => (float)
* color => (ALLEGRO_COLOR) : color of the object -> rgb()
## List
* ArrayPointer => (void *) : Starting point of the array
* Length => (unsigned int) : Length of the array
## Collision
* a => (Object *) : First object
* b => (Object *) : Second object
* status => (bool) : if collided -> true
### void SetVector2D(Vector2D * _ref_vector2d, float x, float y)
Calculates magnitude and set all data
### void SetVector2DMagnitude(Vector2D * _ref_vector2d, float magnitude)
Calculates x and y axis and set all data
### void AddForce(Object * _ref_object, Vector2D force)
Adds vectorial force to the object
### void MakeCollision(Collision * collision)
Makes collision with **collision->a** and **collision->b**
### void Move(Object * _ref_object)
Calculates movement with acceleration,velocity,mass,force,friction
### Object * NewObject()
Creates and memory new Object
### void DrawObject(Object obj)
Draws the object with allegro