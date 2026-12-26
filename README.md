# Gravity_Assist_Simulation
Used Python and Pygame to develop a gravity-assist simulation, applying Newtonian mechanics and gravitational force calculations to model spacecraft trajectories and demonstrate how gravitational interactions can change a spacecraft's velocity and direction.

import pygame
import math

pygame.init()

WIDTH = 1000
HEIGHT = 700

screen = pygame.display.set_mode((WIDTH, HEIGHT))

pygame.display.set_caption( "Gravity Assist Simulation")

clock = pygame.time.Clock()

G = 1.0

planet_mass = 10000

planet_position = [500.0, 350.0]               

planet_velocity = [0.0, 0.8]            

spacecraft_position = [250.0, 250.0]            

spacecraft_velocity = [2.0, 0.5]            

def gravity(position, planet_position):
    displacement = [spacecraft_position[0]-planet_position[0],
        spacecraft_position[1] - planet_position[1]]     
    distance = math.sqrt( (spacecraft_position[0]-planet_position[0])**2 + (spacecraft_position[1]-planet_position[1])**2 )      
    if distance == 0:
        return [0,0]
    acceleration_x = (-G * planet_mass * displacement[0]/distance**3)
    acceleration_y = (-G * planet_mass * displacement[1]/distance**3)
    acceleration = [acceleration_x, acceleration_y]
    return acceleration

dt = 0.05

running = True

while running:
    for event in pygame.event.get():

        if event.type == pygame.QUIT:
            running = False

    screen.fill((0, 0, 0))

    acceleration = gravity(spacecraft_position, planet_position)

    spacecraft_velocity[0] += acceleration[0] * dt
    spacecraft_velocity[1] += acceleration[1] * dt

    spacecraft_position[0] += spacecraft_velocity[0] * dt
    spacecraft_position[1] += spacecraft_velocity[1] * dt

    pygame.draw.circle(
        screen,
        (50, 150, 255),
        (int(planet_position[0]), int(planet_position[1])),
        25
    )

    pygame.draw.circle(
        screen,
        (255, 255, 255),
        (int(spacecraft_position[0]), int(spacecraft_position[1])),
        6
    )

    pygame.display.flip()

    clock.tick(60)

pygame.quit()
