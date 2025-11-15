Welcome to the EduCal- wiki! No Entendi bein la consigna, pero del  TIF parte 1 es la documentación ubicada

# (R.A): Documentación:  

// Encapsula las clases en la organización org.example.model
package org.example.model;

// Crea la clase Person y le asigna 4 atributos: name, surname, age, id
public class Person {
    private String name;
    private String surname;
    private int age;
    private int id;

// Constructor: asigna los valores recibidos a los atributos de la clase
    public Person(String aName, String aSurname, int anAge) {
        this.name = aName;
        this.surname = aSurname;
        this.age = anAge;
    }

// Constructor: asigna los valores recibidos, incluyendo el identificador único (id)
    public Person(String aName, String aSurname, int anAge, int id) {
        this.name = aName;
        this.surname = aSurname;
        this.age = anAge;
        this.id = id;
    }

// Getter: devuelve el nombre
    public String getName() {
        return name;
    }

// Setter: cambia el valor del nombre
    public void setName(String name) {
        this.name = name;
    }

// Getter: devuelve el apellido
    public String getSurname() {
        return surname;
    }

// Setter: cambia el valor del apellido
    public void setSurname(String surname) {
        this.surname = surname;
    }

// Getter: devuelve la edad
    public int getAge() {
        return age;
    }

// Setter: cambia el valor de la edad
    public void setAge(int age) {
        this.age = age;
    }

// Getter: devuelve el identificador único
    public int getId() {
        return id;
    }

// Setter: cambia el valor del identificador
    public void setId(int id) {
        this.id = id;
    }
}


________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________
                
 
// Paquete donde se encuentra esta clase (DAO = Data Access Object)
// "org.example.DAO" indica la ruta lógica del paquete dentro del proyecto.
package org.example.DAO;
// Importamos la clase Person del paquete model (para manipular objetos de tipo Persona)
import org.example.model.Person;
// Importamos librerías necesarias para conectarnos a la base de datos (JDBC)
import java.sql.*;        //Incluye Connection, DriverManager, PreparedStatement, ResultSet, etc.
import java.util.ArrayList;
import java.util.List; 
// Implementamos la clase PersonDAOH2Impl que cumple con la interfaz PersonDAO.
// "H2" indica que la base de datos usada es H2 (una base de datos liviana, en memoria o en archivo).
public class PersonDAOH2Impl implements PersonDAO{

// Constantes con los datos de conexión a la base H2:
    private static final String URL = "jdbc:h2:./data/test";  // Ruta del archivo de base de datos
    private static final String USER = "sa";          // Usuario por defecto de H2
    private static final String PASSWORD = "";    // Contraseña vacía por defecto
    private static final String TABLE_NAME = "persons";   // Nombre de la tabla donde se guardarán los datos

//Constructor: se ejecuta al crear una instancia de esta clase.
// Su función es asegurarse de que la tabla exista (si no, la crea).
    public PersonDAOH2Impl() {
        try {
// Conexión con la base de datos usando connection en un getter
            Connection connection = DriverManager.getConnection(URL, USER, PASSWORD);
// Objeto Statement: permite ejecutar sentencias SQL simples (sin parámetros)
            Statement statement = connection.createStatement();
// Sentencia SQL: crea la tabla "persons" si no existe
            String createTableQuery = "CREATE TABLE IF NOT EXISTS " + TABLE_NAME + "(id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(255), surname VARCHAR(255), age INT)";
// Ejecuta la creación de la tabla
            statement.executeUpdate(createTableQuery);
// Cierra los recursos (buena práctica)
            statement.close();
            connection.close();
        } catch (SQLException e) {
// Captura y muestra cualquier error de SQL
            e.printStackTrace();
        }
    }
// Método para guardar una persona en la base de datos
    // "Override" indica que este método sobrescribe el definido en la interfaz PersonDAO
    @Override
    public Person savePerson(Person person) {
        try {
// Conectamos con la base de datos
            Connection connection = DriverManager.getConnection(URL, USER, PASSWORD);
// Creamos la sentencia SQL para insertar datos (usamos ? para evitar inyección SQL)
            String insertQuery = "INSERT INTO " + TABLE_NAME + "(name, surname, age) VALUES (?, ?, ?)";
// PreparedStatement: nos permite insertar parámetros de forma segura
// Reemplazamos los ? con los valores del objeto person
            PreparedStatement preparedStatement = connection.prepareStatement(insertQuery);
// Primer parámetro → name
            preparedStatement.setString(1, person.getName());
// Segundo → surname
            preparedStatement.setString(2, person.getSurname());
// Tercer → age
            preparedStatement.setInt(3, person.getAge());
// Ejecutamos la inserción en la base de datos
            preparedStatement.executeUpdate();
// Cerramos los recursos
            preparedStatement.close();
            connection.close();

        } catch (SQLException e) {
            e.printStackTrace();
        }
// Aquí podríamos obtener el ID generado automáticamente por la base
        // por ejemplo con "RETURN_GENERATED_KEYS" si queremos asignarlo al objeto.
        // person.setId(generatedId);
 //person.setId(????)
        // Devolvemos el objeto persona (ya guardado)
        return person;
    }
// Método que obtiene todas las personas guardadas en la base de datos
    @Override
    public List<Person> getAllPersons() {
// Creamos una lista vacía donde guardaremos los objetos Person recuperados
        List<Person> persons = new ArrayList<>();

        try {
// Conectamos a la base de datos
            Connection connection = DriverManager.getConnection(URL, USER, PASSWORD);
// Usamos Statement para ejecutar una consulta simple
            Statement statement = connection.createStatement();
// Consulta SQL: selecciona todos los registros de la tabla persons
            String selectQuery = "SELECT * FROM " + TABLE_NAME;
// Ejecutamos la consulta y guardamos los resultados en un ResultSet
            ResultSet resultSet = statement.executeQuery(selectQuery);
// Recorremos los resultados fila por fila
            while (resultSet.next()) {
// Obtenemos los datos de cada columna
                String name = resultSet.getString("name");//Datos de columna name.
                String surname = resultSet.getString("surname");//Datos de columna surname
                int age = resultSet.getInt("age");//Datos de columna age.
// Creamos un nuevo objeto Person con esos datos
                Person person = new Person(name, surname, age);
// Lo agregamos a la lista
                persons.add(person);
            }
// Cerramos todos los recursos usados
            resultSet.close();
//Libera recursos de la BD del objeto
            statement.close();
//Cierra la coneccion con la BD liberando los recursos JDBC
            connection.close();
//Procesa errores de la BD
        } catch (SQLException e) {
/Imprime una lista de los errores o excepciones en la BD
            e.printStackTrace();
        }
// Mensaje opcional de confirmación (solo visible en consola)
        System.out.println("Persons saved!");
// Devolvemos la lista con todas las personas encontradas
        return persons;
    }

}

________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________

package org.example.DAO;
#encapsula la clase interface person en la organización org/example model.

import org.example.model.Person;
#importa la clase persona
import java.util.List;
#importa la lista de del paquete (java.util).
public interface PersonDAO {
#hace una clase en interface person.3
    public Person savePerson(Person person);
#guarda un objeto person y lo retorna.
    public List<Person> getAllPersons();
#devuelve la lista de objetos de person.
}