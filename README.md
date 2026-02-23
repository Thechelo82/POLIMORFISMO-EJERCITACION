# POLIMORFISMO-EJERCITACION

Rta_2 :
class Animal:
    def hacerSonido(self):
        pass

class Perro(Animal):
    def hacerSonido(self):
        return "Guau"

class Gato(Animal):
    def hacerSonido(self):
        return "Miau"


animales = [Perro(), Gato(), Perro()]

for animal in animales:
    print(animal.hacerSonido())


Rta_3:

class Vehiculo:
    def mover(self):
        pass

class Coche(Vehiculo):
    def mover(self):
        return "El coche se mueve con motor"

class Bicicleta(Vehiculo):
    def mover(self):
        return "La bicicleta se mueve pedaleando"


def mover_vehiculos(lista):
    for v in lista:
        print(v.mover())


vehiculos = [Coche(), Bicicleta(), Coche()]
mover_vehiculos(vehiculos)

Rta_4 :

class Empleado:
    def calcularSalario(self):
        pass

class EmpleadoPorHora(Empleado):
    def __init__(self, horas, pago_hora):
        self.horas = horas
        self.pago_hora = pago_hora

    def calcularSalario(self):
        return self.horas * self.pago_hora

class EmpleadoFijo(Empleado):
    def __init__(self, salario_mensual):
        self.salario_mensual = salario_mensual

    def calcularSalario(self):
        return self.salario_mensual


empleados = [
    EmpleadoPorHora(40, 1000),
    EmpleadoFijo(150000),
    EmpleadoPorHora(30, 1200)
]

total = 0

for e in empleados:
    total += e.calcularSalario()

print("Salario total:", total)


5_Rta : 

class Pago:
    def procesarPago(self, monto):
        pass

class TarjetaCredito(Pago):
    def procesarPago(self, monto):
        return f"Pago de ${monto} procesado con Tarjeta de Crédito"

class PayPal(Pago):
    def procesarPago(self, monto):
        return f"Pago de ${monto} procesado con PayPal"


pagos = [
    TarjetaCredito(),
    PayPal(),
    TarjetaCredito()
]

for p in pagos:
    print(p.procesarPago(5000))
