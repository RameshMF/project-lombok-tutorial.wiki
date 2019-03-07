In this post, I will show you how to generate the getter, setter, and constructors automatically in Java projects using Project Lombok annotations - @Getter, @Setter, @NoArgsConstructor, and @AllArgsConstructor.

Project Lombok is a very useful tool for Java projects to reduce boiler-plate code so in this example I will demonstrate by automatically generating getter, setter, and constructors for User class.
## Project Lombok Maven
1. Create a simple maven project using - https://www.javaguides.net/2018/11/how-to-create-simple-maven-project-in.html 
2. Add the below dependency in your maven project pom.xml file:
```xml
<!-- https://mvnrepository.com/artifact/org.projectlombok/lombok -->
<dependency>
	<groupId>org.projectlombok</groupId>
	<artifactId>lombok</artifactId>
	<version>1.18.4</version>
	<scope>provided</scope>
</dependency>
```
## Adding the Lombok Plugin in IDE (Eclipse)
Here are the installation steps for Windows:

* Downloaded jar from https://projectlombok.org/download or use the jar which is downloaded from your maven build.
* Execute command in terminal: java -jar lombok.jar
* This command will open window as shown in the picture below, install and quit the installer and restart eclipse.

Let's first look at a sample of code which has a boilerplate code. Let's create a User class with a getter, setter, and constructors.
```java
package net.javaguides.lombok;

/**
 * 
 * @author Ramesh Fadatare
 *
 */
public class User {

    private long id;
    private String firstName;
    private String lastName;
    private int age;
    private String gender;

    public User() {}

    public User(long id, String firstName, String lastName, int age, String gender) {
        super();
        this.id = id;
        this.firstName = firstName;
        this.lastName = lastName;
        this.age = age;
        this.gender = gender;
    }

    public long getId() {
        return id;
    }
    public void setId(long id) {
        this.id = id;
    }
    public String getFirstName() {
        return firstName;
    }
    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }
    public String getLastName() {
        return lastName;
    }
    public void setLastName(String lastName) {
        this.lastName = lastName;
    }
    public int getAge() {
        return age;
    }
    public void setAge(int age) {
        this.age = age;
    }
    public String getGender() {
        return gender;
    }
    public void setGender(String gender) {
        this.gender = gender;
    }
}
```
With Project Lombok, we can remove getter method, setter method, default constructor and parameterized constructor in User class by adding by @Getter, @Setter, @NoArgsConstructor, and @AllArgsConstructor:
```java
package net.javaguides.lombok.constructor;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
@ToString
public class UserLombokModel {
    private long id;
    private String firstName;
    private String lastName;
    private int age;
    private String gender;
}
```
## Testing
As you installed Lombok plugin in eclipse so we can test Project Lombok annotations:
```java
package net.javaguides.lombok.constructor;

public class LombokTest {
    public static void main(String[] args) {
        // test constructor
        UserLombokModel lombokModel = new UserLombokModel(100, "Ramesh", "Fadatare", 28, "Male");
        System.out.println(lombokModel.toString());

        UserLombokModel lombokMdl = new UserLombokModel();

        // test getter and setter methods
        lombokMdl.setId(100 L);
        lombokMdl.setFirstName("Ramesh");
        lombokMdl.setLastName("Fadatare");
        lombokMdl.setAge(28);
        lombokMdl.setGender("Male");

        System.out.println(lombokMdl.getId());
        System.out.println(lombokMdl.getFirstName());
        System.out.println(lombokMdl.getLastName());
        System.out.println(lombokMdl.getGender());
        System.out.println(lombokMdl.getAge());

    }
}
```
Note that we have tested a getter method, setter method, default constructor and parameterized constructor in the above example.
### Output

diagram here

We can declare getter, setter only for some properties by using @Getter, @Setter annotation for those properties. For example, If we only need Getter, Setter method for property firstName, lastName in User class, we can declare as below:
```java
import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

@AllArgsConstructor
@NoArgsConstructor
@ToString
public class UserLombokModel {
    private long id;

    @Getter
    @Setter
    private String firstName;

    @Getter
    @Setter
    private String lastName;
    private int age;
    private String gender;
}
```