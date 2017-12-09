** This documentation will briefly cover the following objects/behaviors and give a few code examples:


|~| Particle
|~| ParticleBehaviour
|~| SpringDamper
|~| Aerodynamics
|~| ClothBehaviour


*** Particle
|void AddForce(Vector3)| Add a force to the particle |
|Vector3 Update(float)| Calculates the particle's new velocity and position based on delta time|
|void ZeroForces()| Sets the particle's 'force' to zero|
|void ZeroVelocity()| Sets the particle's 'velocity' to zero|
*** Code Example:
#+BEGIN_EXAMPLE 
public Vector3 Update(float deltaTime)
        {
            acceleration = force / mass;
            velocity += acceleration * deltaTime;
            position += velocity * deltaTime;
            force = Vector3.zero;
            return position;
        }
#+END_EXAMPLE

*** ParticleBehaviour
|void FixedUpdate()| Update the gameobject's transform with the position of the particle|
*** Code Example:
#+BEGIN_EXAMPLE 
void FixedUpdate()
        {
            if (_collider.resolution == null)
            {
                _collider.resolution += colresolution;
            }
            
            if (particle.isKinematic == false)
            {
                transform.position = particle.Update(Time.fixedDeltaTime);
                GetComponentInChildren<MeshRenderer>().material.color = Color.white;
            }

            if (particle.isKinematic == true)
            {
                particle.ZeroForces();
                particle.ZeroVelocity();

                //CHANGE THE COLOR TO RED
                GetComponentInChildren<MeshRenderer>().material.color = Color.black;
            }
        }
#+END_EXAMPLE

*** SpringDamper
|void CalculateForces()| Calculates a force and applies it to both particles|
|void TestDamperTear()| Assigns the field 'isBroken' the value of true if the distance between both particles is greater than the field 'damperTearCoefficent'|
*** Code Example:
#+BEGIN_EXAMPLE 
public void CalculateForces()
        {
            //CALCULATE THE UNIT LENGTH BETWEEN TWO VECTORS
            Vector3 length = two.Position - one.Position;
            float L = length.magnitude;
            Vector3 E = length / L;

            //CALCULATE THE 1D VELOCITIES
            Vector3 vOne = one.Velocity;
            Vector3 vTwo = two.Velocity;
            float v1 = Vector3.Dot(E, vOne);
            float v2 = Vector3.Dot(E, vTwo);

            //CONVERT FROM 1D TO 3D
            float sMinusd = -Ks * (Lo - L) - Kd * (v1 - v2);
            Vector3 force = sMinusd * E;

            one.AddForce(force);
            two.AddForce(-force);
        }

public void TestDamperTear()
        {
            var dist = Vector3.Distance(two.Position, one.Position);
            if(dist > damperTearCoefficent)
            {
                //DELETE THIS SPRING DAMPER
                isBroken = true;
            }
        }
#+END_EXAMPLE

*** Aerodynamics
|void UpdateAerodynamics(float, float, Vector3)| Updates the fields '_Cd', '_p', and '_windDirection'|
|void CalculateForces(List<Particle>)| Calculates a force and applies it to each particle|
*** Code Example:
#+BEGIN_EXAMPLE 
public void UpdateAerodynamics(float dragCo, float airDensity, Vector3 windDirection)
        {
            _Cd = dragCo;
            _p = airDensity;
            _windDirection = windDirection;
        }

        public void CalculateForces(List<Particle> aeroParticles)
        {
            if(aeroParticles.Count < 3)
            {
                return;
            }

            Vector3 p1 = aeroParticles[0].Position;
            Vector3 p2 = aeroParticles[1].Position;
            Vector3 p3 = aeroParticles[2].Position;

            Vector3 v1 = aeroParticles[0].Velocity;
            Vector3 v2 = aeroParticles[1].Velocity;
            Vector3 v3 = aeroParticles[2].Velocity;

            Vector3 vSurface = (v1 + v2 + v3) / 3.0f; //AVERAGE VELOCITY CALCULATION

            Vector3 v = vSurface - _windDirection;

            Vector3 n = Vector3.Cross((p2 - p1), (p3 - p1)) / (Vector3.Cross((p2 - p1), (p3 - p1))).magnitude; //NORMALIZED SURFACE NORMAL
            Vector3 nStar = Vector3.Cross((p2 - p1), (p3 - p1)); //NON NORMALIZED SURFACE NORMAL

            float Ao = 0.5f * (Vector3.Cross((p2 - p1), (p3 - p1))).magnitude;
            float A = Ao * (Vector3.Dot(v, n) / v.magnitude); //AREA OF TRIANGE CALCULATION

            var vMagSquared = Mathf.Pow(v.magnitude, 2);

            Vector3 force = -0.5f * _p * vMagSquared * _Cd * A * n;
            force /= 3; //DIVIDE THE FORCE BY 3

            aeroParticles.ForEach(x =>
            {
                x.AddForce(force);
            }); //APPLY THE CALCULATED FOR TO EACH PARTICLE IN THE TRIANGLE
        }
#+END_EXAMPLE

*** ClothBehaviour
|void Start()| Generates a grid of particles and applies spring dampers|
|void FixedUpdate()| Updates each spring damper, checks if the spring damper is broken, and calculates the triangles needed for aerodynamics|
|Vector3 gravity()| Returns the Vector3 representation of gravity|
|void ToggleGravity()| Turns the gravity on or off|
|void ToggleClothActive()| Enables or disables the 'cloth'|
|void ToggleWind()| Turns the wind on or off|
*** Code Example:
#+BEGIN_EXAMPLE 
void FixedUpdate()
        {
            for(int i = 0; i < dampers.Count; i++)
            {
                if (dampers[i] == null)
                {
                    continue;
                }

                dampers[i].TestDamperTear();
                if (dampers[i].isBroken)
                {
                    //DELETE THIS DAMPER
                    dampers.Remove(dampers[i]);
                    dampers[i] = null;
                }
                
                if (isActive == true)
                {
                    if(dampers[i] == null)
                    {
                        continue;
                    }

                    dampers[i].Ks = springConstant;
                    dampers[i].Kd = dampingFactor;

                    if (useGravity == true)
                    {
                        dampers[i].One.AddForce(gravity());
                        dampers[i].Two.AddForce(gravity());
                    }

                    dampers[i].CalculateForces();
                }
            }
            
            if (isActive)
            {
                if(windActive)
                {
                    aero.UpdateAerodynamics(windDragCoefficient, airDensity, WindDirection); //UPDATE THE AERODYNAMICS OBJECT

                    //FORWARD 
                    int xIncrementor = 1;
                    for (int i = 0; i < particles.Count; i++)
                    {
                        if (i + Columns > (Rows * Columns) - 1)
                        {
                            continue; //TOP OF GRID CHECK
                        }

                        if (xIncrementor == Rows)
                        {
                            xIncrementor = 1; //RESET THE INCREMENTOR
                            continue;
                        }

                        var one = particles[i];
                        var two = particles[i + 1];
                        var three = particles[i + Columns];

                        List<Particle> tri = new List<Particle> { one, two, three };
                        aero.CalculateForces(tri);

                        xIncrementor++;
                    }

                    //REVERSE
                    xIncrementor = 1;
                    int count = 1;
                    for (int i = 0; i < particles.Count; i++)
                    {
                        if(count <= Rows)
                        {
                            count++;
                            continue;
                        }

                        if (xIncrementor == Rows)
                        {
                            xIncrementor = 1; //RESET THE INCREMENTOR
                            continue;
                        }

                        var one = particles[i];
                        var two = particles[i + 1];
                        var three = particles[i - Columns];

                        List<Particle> tri = new List<Particle> { one, two, three };
                        aero.CalculateForces(tri);

                        xIncrementor++;
                    }
                }
            }

            else
            {
                particles.ForEach(x =>
                {
                    x.ZeroForces();
                    x.ZeroVelocity();
                });
            }
        }
#+END_EXAMPLE