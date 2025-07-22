class Superhero:
    def __init__(self, name, power, strength):
        self.name = name
        self.power = power
        self.strength = strength

    def show_info(self):
        print(f"Superhero: {self.name}")
        print(f"Power: {self.power}")
        print(f"Strength: {self.strength}")

    def fight(self):
        print(f"{self.name} fights using {self.power}!")


# Inheritance
class FlyingHero(Superhero):
    def __init__(self, name, power, strength, flight_speed):
        super().__init__(name, power, strength)
        self.flight_speed = flight_speed

    # Override method
    def fight(self):
        print(f"{self.name} flies at speed {self.flight_speed} km/h and fights with {self.power}!")



hero1 = Superhero("Strongman", "Super Strength", 90)
hero2 = FlyingHero("Skyblade", "Laser Eyes", 70, 300)

hero1.show_info()
hero1.fight()
print()
hero2.show_info()
hero2.fight()




Assignment 2 

from abc import ABC, abstractmethod

# Abstract base class
class Vehicle(ABC):
    @abstractmethod
    def move(self):
        pass

class Car(Vehicle):
    def move(self):
        print("Driving a car 🚗")

class Plane(Vehicle):
    def move(self):
        print("Flying a plane ✈️")

# Usage
vehicles = [Car(), Plane()]

for v in vehicles:
    v.move()

