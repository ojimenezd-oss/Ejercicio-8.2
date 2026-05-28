# Ejercicio-8.2
Ejercicio 8.2 pagina 483 (Texto: Ejercicios de programación)

from tkinter import *
import math


# Clase Notas
class Notas:

    def __init__(self):

        self.listaNotas = [0, 0, 0, 0, 0]

    # Método promedio
    def calcularPromedio(self):

        suma = 0

        for nota in self.listaNotas:
            suma = suma + nota

        promedio = suma / 5

        return promedio

    # Método desviación
    def calcularDesviacion(self):

        promedio = self.calcularPromedio()

        suma = 0

        for nota in self.listaNotas:

            suma = suma + (nota - promedio) ** 2

        desviacion = math.sqrt(suma / 5)

        return desviacion

    # Método mayor
    def calcularMayor(self):

        mayor = self.listaNotas[0]

        for nota in self.listaNotas:

            if nota > mayor:

                mayor = nota

        return mayor

    # Método menor
    def calcularMenor(self):

        menor = self.listaNotas[0]

        for nota in self.listaNotas:

            if nota < menor:

                menor = nota

        return menor


# Clase ventana principal
class VentanaPrincipal:

    def __init__(self):

        self.ventana = Tk()

        self.ventana.title("Notas")
        self.ventana.geometry("400x350")
        self.ventana.resizable(False, False)

        self.nota1 = Label(
            self.ventana,
            text="Nota 1:")

        self.nota1.place(x=30, y=20)

        self.campoNota1 = Entry(self.ventana)

        self.campoNota1.place(
            x=120,
            y=20,
            width=150)

        self.nota2 = Label(
            self.ventana,
            text="Nota 2:")

        self.nota2.place(x=30, y=50)

        self.campoNota2 = Entry(self.ventana)

        self.campoNota2.place(
            x=120,
            y=50,
            width=150)

        self.nota3 = Label(
            self.ventana,
            text="Nota 3:")

        self.nota3.place(x=30, y=80)

        self.campoNota3 = Entry(self.ventana)

        self.campoNota3.place(
            x=120,
            y=80,
            width=150)

        self.nota4 = Label(
            self.ventana,
            text="Nota 4:")

        self.nota4.place(x=30, y=110)

        self.campoNota4 = Entry(self.ventana)

        self.campoNota4.place(
            x=120,
            y=110,
            width=150)

        self.nota5 = Label(
            self.ventana,
            text="Nota 5:")

        self.nota5.place(x=30, y=140)

        self.campoNota5 = Entry(self.ventana)

        self.campoNota5.place(
            x=120,
            y=140,
            width=150)

        self.calcular = Button(
            self.ventana,
            text="Calcular",
            command=self.calcularResultados)

        self.calcular.place(
            x=60,
            y=190,
            width=100)

        self.limpiar = Button(
            self.ventana,
            text="Limpiar",
            command=self.limpiarCampos)

        self.limpiar.place(
            x=190,
            y=190,
            width=100)

        self.promedio = Label(
            self.ventana,
            text="Promedio = ")

        self.promedio.place(x=30, y=240)

        self.desviacion = Label(
            self.ventana,
            text="Desviación = ")

        self.desviacion.place(x=30, y=270)

        self.mayor = Label(
            self.ventana,
            text="Nota mayor = ")

        self.mayor.place(x=30, y=300)

        self.menor = Label(
            self.ventana,
            text="Nota menor = ")

        self.menor.place(x=30, y=330)

    def calcularResultados(self):

        notas = Notas()

        notas.listaNotas[0] = float(
            self.campoNota1.get() )

        notas.listaNotas[1] = float(
            self.campoNota2.get()  )

        notas.listaNotas[2] = float(
            self.campoNota3.get() )

        notas.listaNotas[3] = float(
            self.campoNota4.get() )

        notas.listaNotas[4] = float(
            self.campoNota5.get()  )

        self.promedio.config(
            text="Promedio = " +
            str(
                round(
                    notas.calcularPromedio(),
                    2
                )
            )
        )

        self.desviacion.config(
            text="Desviación = " +
            str(
                round(
                    notas.calcularDesviacion(),
                    2
                )
            )
        )

        self.mayor.config(
            text="Nota mayor = " +
            str(
                notas.calcularMayor()
            )
        )

        self.menor.config(
            text="Nota menor = " +
            str(
                notas.calcularMenor()
            )
        )

    def limpiarCampos(self):

        self.campoNota1.delete(0, END)
        self.campoNota2.delete(0, END)
        self.campoNota3.delete(0, END)
        self.campoNota4.delete(0, END)
        self.campoNota5.delete(0, END)

        self.promedio.config(
            text="Promedio = ")

        self.desviacion.config(
            text="Desviación = ")

        self.mayor.config(
            text="Nota mayor = ")

        self.menor.config(
            text="Nota menor = ")

    def ejecutar(self):

        self.ventana.mainloop()



class Principal:

    def main():

        ventana = VentanaPrincipal()

        ventana.ejecutar()


Principal.main()
