# Tatiana-Sarabia
from abc import ABC, abstractmethod
#Tatiana Sarabia
# 1. ENCAPSULAMIENTO
class Vehiculo(ABC):
    def __init__(self, id_unico, modelo, velocidad_maxima, capacidad_carga):
        self._id_unico = id_unico
        self._modelo = modelo
        self._velocidad_maxima = velocidad_maxima
        self._capacidad_carga = capacidad_carga
        self._estrategia_conduccion = None

    # Getters y Setters
    def get_modelo(self):
        return self._modelo

    def set_modelo(self, nuevo_modelo):
        self._modelo = nuevo_modelo

    def get_velocidad_maxima(self):
        return self._velocidad_maxima

    def set_velocidad_maxima(self, nueva_velocidad):
        self._velocidad_maxima = nueva_velocidad

    def get_capacidad_carga(self):
        return self._capacidad_carga

    def set_capacidad_carga(self, nueva_capacidad):
        self._capacidad_carga = nueva_capacidad

    def set_estrategia_conduccion(self, estrategia):
        self._estrategia_conduccion = estrategia
    # 2. ABSTRACCIÓN# 
    @abstractmethod
    def acelerar(self):
        pass

    @abstractmethod
    def frenar(self):
        pass

    @abstractmethod
    def informar_estado(self):
        pass

    def __str__(self):
        return (f"[{self.__class__.__name__}] ID: {self._id_unico} | "
                f"Modelo: {self._modelo} | Velocidad Máx: {self._velocidad_maxima} km/h | "
                f"Capacidad: {self._capacidad_carga} kg")
    # 6.a) SOBRECARGA DE OPERADOR 
    def __eq__(self, other):
        return isinstance(other, Vehiculo) and (
            self._modelo == other._modelo and
            self._velocidad_maxima == other._velocidad_maxima
        )
# 5.a) STRATEGY PATTERN
class EstrategiaConduccion(ABC):
    @abstractmethod
    def ejecutar(self, vehiculo):
        pass
class ModoEconomico(EstrategiaConduccion):
    def ejecutar(self, vehiculo):
        velocidad = vehiculo.get_velocidad_maxima() * 0.6
        print(f"{vehiculo.get_modelo()} acelera en modo económico a {velocidad:.1f} km/h (ahorrando energía).")
class ModoDeportivo(EstrategiaConduccion):
    def ejecutar(self, vehiculo):
        velocidad = vehiculo.get_velocidad_maxima() * 0.9
        print(f"{vehiculo.get_modelo()} acelera en modo deportivo a {velocidad:.1f} km/h (máximo rendimiento).")
# RETO ADICIONAL:
#    Estrategia "Emergencia" donde el vehículo sobrepasa su límite.
class ModoEmergencia(EstrategiaConduccion):
    def ejecutar(self, vehiculo):
        velocidad = vehiculo.get_velocidad_maxima() * 1.2
        print(f"{vehiculo.get_modelo()} activa el MODO EMERGENCIA.")
        print(f"Operando bajo condiciones especiales.")
        print(f"Velocidad temporal: {velocidad:.1f} km/h (superando el límite de {vehiculo.get_velocidad_maxima()} km/h).")
# 3. HERENCIA Y 4. POLIMORFISMO
class Automovil(Vehiculo):
    def acelerar(self):
        if self._estrategia_conduccion:
            self._estrategia_conduccion.ejecutar(self)
        else:
            print(f"{self._modelo} no tiene estrategia de conducción asignada.")

    def frenar(self):
        print(f"{self._modelo} frena suavemente.")

    def informar_estado(self):
        print(f"Automóvil {self._modelo} en buen estado y listo para conducir.")

    def maniobra_evasiva(self):
        print(f"{self._modelo} ejecuta una maniobra evasiva rápida con éxito.")


class Camion(Vehiculo):
    def acelerar(self):
        if self._estrategia_conduccion:
            self._estrategia_conduccion.ejecutar(self)
        else:
            print(f"{self._modelo} no tiene estrategia de conducción asignada.")

    def frenar(self):
        print(f"{self._modelo} aplica frenos de aire con potencia controlada.")

    def informar_estado(self):
        print(f"Camión {self._modelo} cargado y operativo.")

    def engranar_remolque(self):
        print(f"{self._modelo} ha engranado correctamente el remolque.")


class Motocicleta(Vehiculo):
    def acelerar(self):
        if self._estrategia_conduccion:
            self._estrategia_conduccion.ejecutar(self)
        else:
            print(f"{self._modelo} no tiene estrategia de conducción asignada.")

    def frenar(self):
        print(f"{self._modelo} utiliza frenos de disco de alta precisión.")

    def informar_estado(self):
        print(f"Motocicleta {self._modelo} lista para recorrer la carretera.")

    def maniobra_evasiva(self):
        print(f"{self._modelo} realiza una maniobra evasiva ágil para evitar obstáculos.")
# 5.b) DECORATOR PATTERN
class VehiculoDecorator(Vehiculo):
    def __init__(self, vehiculo):
        self._vehiculo = vehiculo

    def acelerar(self):
        self._vehiculo.acelerar()

    def frenar(self):
        self._vehiculo.frenar()

    def informar_estado(self):
        self._vehiculo.informar_estado()


class PilotoAutomatico(VehiculoDecorator):
    def acelerar(self):
        print(f"Piloto automático activado.")
        self._vehiculo.acelerar()


class AsistenteEstacionamiento(VehiculoDecorator):
    def informar_estado(self):
        self._vehiculo.informar_estado()
        print("Asistente de estacionamiento activo.")
# 5.c) SINGLETON PATTERN
class ControlDeFlota:
    _instancia = None

    def __new__(cls):
        if cls._instancia is None:
            cls._instancia = super(ControlDeFlota, cls).__new__(cls)
            cls._instancia._vehiculos = []
        return cls._instancia

    def mostrar_flota(self):
        print("\nFlota de vehículos registrados:")
        for v in self._vehiculos:
            print(" -", v)
    # 6.b) SOBRECARGA DEL OPERADOR 
    def __add__(self, vehiculo):
        self._vehiculos.append(vehiculo)
        print(f"Vehículo '{vehiculo.get_modelo()}' agregado a la flota.")
        return self
# Simulación del sistema
if __name__ == "__main__":
    # Crear vehículos
    auto1 = Automovil("A001", "Toyota Corolla", 180, 500)
    camion1 = Camion("C001", "Volvo FH", 120, 5000)
    moto1 = Motocicleta("M001", "Yamaha MT-07", 220, 200)

    # Crear control de flota (Singleton)
    control = ControlDeFlota()

    # Agregar vehículos a la flota usando operador +
    control + auto1
    control + camion1
    control + moto1

    control.mostrar_flota()

    # Asignar estrategias de conducción (Strategy Pattern)
    auto1.set_estrategia_conduccion(ModoEconomico())
    camion1.set_estrategia_conduccion(ModoEmergencia())  # Reto adicional
    moto1.set_estrategia_conduccion(ModoDeportivo())

    # Pruebas de conducción
    print("\nPRUEBAS DE CONDUCCIÓN:")
    auto1.acelerar()
    camion1.acelerar()
    moto1.acelerar()

    # Funciones especiales (Decorator Pattern)
    print("\nFUNCIONES ESPECIALES:")
    auto1.maniobra_evasiva()
    camion1.engranar_remolque()
    moto1.maniobra_evasiva()

    # Comparaciones (Sobrecarga de ==)
    print("\nCOMPARACIONES:")
    print(f"¿auto1 == moto1? → {auto1 == moto1}")
    print(f"¿auto1 == Automovil('A001', 'Toyota Corolla', 180, 500)? → {auto1 == Automovil('A001', 'Toyota Corolla', 180, 500)}")
