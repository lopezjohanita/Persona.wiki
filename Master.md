Welcome to the Persona wiki!

// echo "# lopezjohanita" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/lopezjohanita/lopezjohanita.git
git push -u origin main
//


public class Formas {

    protected String color;

    public Formas(String color) {
        this.color = color;
    }

    public void dibujar() {
        System.out.println("Dibujando una forma de color " + color);
    }

    public void establecerColor(String color) {
        this.color = color;
    }
}

public class Circulo extends Formas {
    private double radio;

    public Circulo(String color, double radio) {
        super(color);
        this.radio = radio;
    }

    public void dibujar() {
        System.out.println("Dibujando un círculo de radio " + radio + " y color " + color);
    }

    public double calcularRadio() {
        return radio;
    }
}

public class Linea extends Formas {
    private double largo;

    public Linea(String color, double largo) {
        super(color);
        this.largo = largo;
    }

    public void dibujar() {
        System.out.println("Dibujando una línea de largo " + largo + " y color " + color);
    }
}

public class Triangulo extends Formas {
    private double angulo;

    public Triangulo(String color, double angulo) {
        super(color);
        this.angulo = angulo;
    }

    public void dibujar() {
        System.out.println("Dibujando un triángulo con ángulo " + angulo + " y color " + color);
    }

    public double calcularArea() {
        // Implementa el cálculo del área del triángulo aquí
        return 0.0;
    }
}

public class Cuadrado extends Formas {
    private double lado;

    public Cuadrado(String color, double lado) {
        super(color);
        this.lado = lado;
    }

    public void dibujar() {
        System.out.println("Dibujando un cuadrado de lado " + lado + " y color " + color);
    }

    public double calcularArea() {
       
       
        return 0.0;
    }
}
    
