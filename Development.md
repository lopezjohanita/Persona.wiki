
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