# Setting up development environment

The framework requires JDK8 and an IDE with Maven support

## IDE

Download Eclipse installer:

    https://wiki.eclipse.org/Eclipse_Installer


Install Eclipse using the eclipse installer using the setup file:

    https://drive.google.com/file/d/0B9DieWSDMTPaaENscEtrVG9jWWc/view?usp=sharing

Add user products:

![eclipseinstaller1](https://user-images.githubusercontent.com/1080738/31090990-d6c4f7aa-a7a9-11e7-9969-045e9afb86f6.png)

Select the JavaFXGameAPI_eclipse.setup file:

![eclipseinstaller2](https://user-images.githubusercontent.com/1080738/31090848-66c0af80-a7a9-11e7-81ed-f7b1a853d558.png)

Select the imported user product and press next:

![eclipseinstaller3](https://user-images.githubusercontent.com/1080738/31090847-66a1b2c4-a7a9-11e7-8d95-eeda970e709e.png)

Follow the installation wizard to finish, no projects should be checked, and no changes should be made on the confirmation page.

Clone the git project JavaFXGameAPI to your workspace with the command (or using eclipse):

    git clone https://github.com/kristianw87/JavaFXGameAPI.git

Import the root pom.xml file your Java IDE of choice (Eclipse eller IntelliJ) and run the maven build package. Jar file for the framework is then built into the target folder for JavaFxGameAPI.

## SceneBuilder
Download and install SceneBuilder for Java 8:

http://gluonhq.com/products/scene-builder/#download

In SceneBuilder import in the following order (Maven dependencies must have been resolved and the JavaFXGameAPI-framework must have been packaged):

    {UserFolder}/.m2/repository/org/jbox2d/jbox2d-library/2.2.1.1/jbox2d-library.2.2.1.1.jar
    {git clone directory}/JavaFXGameAPI/JavaFXGameAPI/target/JavaFXGameAPI-framework-1.0.0.jar

1. Open JAR/FXML Manager

![jarfxml_manager](https://user-images.githubusercontent.com/1080738/31055814-f1ab3a52-a6c8-11e7-8b2b-46ec8988fc8f.png)

2. Import using Add Library/FXML from file system

![librarymanager](https://user-images.githubusercontent.com/1080738/31055813-f19266d0-a6c8-11e7-8ac2-32d221295aeb.png)

