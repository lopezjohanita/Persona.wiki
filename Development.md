
    public class Main {
    public static void main(String[] args) {
      
        Persona persona = new Persona("Juan", 30);
        Doctor doctor = new Doctor("Dr. Smith", 40, "Cardiología");
        Deportista deportista = new Deportista("Carlos", 25, "Fútbol");

        System.out.println(persona.obtenerInformacion());
        System.out.println(doctor.obtenerInformacion());
        System.out.println(deportista.obtenerInformacion());
    }
}
    

