# Creating a Sample Drool Project 
Here we are going to build a sample Drools project using maven dependencies, and this will not require any pre-setup of drools in your eclipse to build the project.

In the sample demo project, we will be creating a Maven Project in which with the help of drools we will decide what discount is to be offered on which Bank Card

So let's follow the below steps to build the Maven Drools Project

Open the eclipse and go to File -> New -> Project

One window will open search for Maven -> Maven Project

![image](https://github.com/NeverGiveUp143/Drools/assets/112794374/9c55a3c4-dc1c-4453-b8ac-4484fce9cae5)

Click next until you get the “Enter a group id for the artifact.” Page

![image](https://github.com/NeverGiveUp143/Drools/assets/112794374/95e8820b-6e94-4dab-ae9e-39a7f0a11666)

Enter Artifact Id as “DroolsDemo”, Group Id as “com.demo” and click Finish

After clicking on Finish project will be created. Now, Expand the project and open the pom.xml

Under the dependencies tag, add below dependency

```

<dependency>
       <groupId>org.drools</groupId>
       <artifactId>drools-compiler</artifactId>
       <version>6.0.1.Final</version>
</dependency>

```
