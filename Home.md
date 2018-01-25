############################# General Points #############################
)-:Cucumber-JVM is a Cucumber implementation for the most popular JVM 
  languages.
)-:Cucumber-JVM currently supports Java.
)-:There are also implementations for the following JVM languages, 
   but as of version 2.1.0, they are unsupported:
    Groovy
    Scala
    Clojure
    Jython
    JRuby
    Rhino JavaScript
    Gosu  

)-:Installation as MAVEN Dependency.
    If you are going to use the lambda expressions API to write the Step
    Definitions, you need:
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-java8</artifactId>
        <version>2.3.1</version>
        <scope>test</scope>
    </dependency>
    
    Otherwise, to write them using annotated methods, you need:
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-java</artifactId>
        <version>2.3.1</version>
        <scope>test</scope>
    </dependency>
    
    While it's not required, we strongly recommend you include one of the 
    Dependency Injection modules as well. This allows you to share state 
    between Step Definitions without resorting to static variables 
    (a common source of flickering scenarios).
    Spring Dependency
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-spring</artifactId>
        <version>2.3.1</version>
        <scope>test</scope>
    </dependency>
    
)-:Running Cucumber : There are several ways to run scenarios with 
   Cucumber-JVM:
    1.JUnit Runner:
      The JUnit runner uses the JUnit framework to run Cucumber. 
      All you need is a single empty class with an annotation:
      
      package mypackage;
      import cucumber.api.junit.Cucumber;
      import org.junit.runner.RunWith;
      @RunWith(Cucumber.class)
      public class RunCukesTest {
      }
      
    To use the JUnit runner you need to add the following dependencies:
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-junit</artifactId>
        <version>2.3.1</version>
        <scope>test</scope>
    </dependency>
    
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.12</version>
        <scope>test</scope>
    </dependency>
    
    2.CLI Runner
      The Command-Line Interface Runner (CLI Runner) is an executable Java
      class that can be run from the command-line, or from any build tool
      such as Gradle or Ant.
      
      java cucumber.api.cli.Main
      
      This behaves similarly to the cucumber command from Cucumber-Ruby. 
      Run it with --help to see what the options are:
      
      java cucumber.api.cli.Main --help
      
    3.Android Runner
    
    4.Third party runners:
    IntelliJ IDEA and Eclipse have plugins that can run scenarios from 
    within an IDE:

    IntelliJ IDEA(https://www.jetbrains.com/help/idea/cucumber.html)
    Cucumber-Eclipse(https://github.com/cucumber/cucumber-eclipse)
    
)-:Configuration:
   Cucumber has a set of configuration options that can be passed to 
   each runner. 
   1.Configuration options can be passed to the CLI Runner on the 
   command-line. For example:
   java cucumber.api.cli.Main --version
   
   2.The JUnit Runner and Android Runner can also pick up configuration
   options defined via the @CucumberOptions annotation.
   For example,
   @CucumberOptions(plugin = {"pretty", "html:target/cucumber"})
   Used the two formatter plugins pretty and html,
    
   @CucumberOptions(
    features = { "src/test/resources/features" }, 
    glue = { "com.sgcib.risq.drc.controller.bdd" },
    tags = { "~@wip", "~@not-implemented", "@dice" },        
    plugin = { "tzatziki.analysis.exec.gson.JsonEmitterReport:target/dice", 
        "json:target/cucumber.json" }, 
    strict = true
    )
   
   3.Configuration options can also be overridden and passed to any of the
   runners via the cucumber.options Java system property. 
   For example,
   mvn test -Dcucumber.options="--tags @smoke"
)-: Step Definitions
  If you use the cucumber-java8 module, you can write the Step Definitions
  using lambdas:
    package foo;
    import cucumber.api.java8.En;
    public class MyStepdefs implements En {
        public MyStepdefs() {
            Given("I have (\\d+) cukes in my belly", (Integer cukes) -> {
                System.out.format("Cukes: %n\n", cukes);
            });
        }
    }
    
    Annotated methods (Java 6 and onwards)
    If you use the cucumber-java module, you can write them using 
    annotated methods:
    package foo;
    public class MyStepdefs {
        @Given("I have (\\d+) cukes in my belly")
        public void I_have_cukes_in_my_belly(int cukes) {
            System.out.format("Cukes: %n\n", cukes);
        }
    }
########################### Reference Document ###########################

###)Gherkin:
   Cucumber executes your .feature files, and those files contain 
   executable specifications written in a language called Gherkin 
   
   Gherkin is plain-text English (or one of 60+ other languages) with a 
   little extra structure. Gherkin is designed to be easy to learn by 
   non-programmers, yet structured enough to allow concise description 
   of examples to illustrate business rules in most real-world domains.
   
   Here is a sample Gherkin document:

    Feature: Refund item

    Scenario: Jeff returns a faulty microwave
      Given Jeff has bought a microwave for $100
      And he has a receipt
      When he returns the microwave
      Then Jeff should be refunded $100
      
    In Gherkin, each line that isn't blank has to start with a Gherkin 
    keyword, followed by any text you like. The main keywords are:
    Feature
    Scenario
    Given, When, Then, And, But (Steps)
    Background
    Scenario Outline
    Examples
    
    There are a few extra keywords as well:

    """ (Doc Strings)
    | (Data Tables)
    @ (Tags)
    # (Comments)
    
###Feature Introduction

>Every .feature file conventionally consists of a single feature.
>A feature has three basic elements---
 the Feature: keyword, 
 a name (on the same line) 
 and an optional (but highly recommended) description that can 
 span multiple lines.
>Cucumber does not care about the name or the description---the purpose is
 simply to provide a place where you can document important aspects of the
 feature, such as a brief explanation and a list of business rules 
 (general acceptance criteria).

Here is an example:
Feature: Refund item

  Sales assistants should be able to refund customers' purchases.
  This is required by the law, and is also essential in order to
  keep customers happy.

  Rules:
  - Customer must present proof of purchase
  - Purchase must be less than 30 days ago

>In addition to a name and a description, features contain a list of 
 Scenarios or Scenario Outlines / Examples, and an optional Background.

## LANGUAGE DETAILS:
>A # language: header on the first line of a feature file tells 
 Cucumber what spoken language to use - for example # language: fr for 
 French. If you omit this header, Cucumber will default to English (en).
  
  Listing the available languages:  cucumber --i18n help
  
  Listing the keywords of a particular language : cucumber --i18n ru (for
  Russian)
  
  Adding a new language:
  It's easy!
    Make a fork of Gherkin3
    Add your language's keywords to gherkin-languages.json
    Commit and push your changes - then send a pull request.
  
  Adding examples for a new language:
  The examples live in the Cucumber codebase.
  Just copy the examples/i18n/en example to a new directory with the same 
  name as the language you added. Then translate everything in there. When 
  you're done you should be able to run rake i18n from the examples/i18n 
  directory.
  
  Selecting a language from the command line:
  You can select a language from the command line using the -L or 
  --language flag, followed by the two-letter language code.
  
>>You can use tagging to group features and scenarios together independent
  of your file and directory structure.  
>>Every scenario consists of a list of steps, which must start with one of
  the keywords Given, When, Then, But or And. Cucumber treats them all the
  same, but you shouldn’t. 
  Here is an example:

# language: fr  
Feature: Serve coffee
  Coffee should not be served until paid for
  Coffee should not be served until the button has been pressed
  If there is no coffee left then money should be refunded

Scenario: Buy last coffee
  Given there are 1 coffees left in the machine
  And I have deposited 1$
  When I press the coffee button
  Then I should be served a coffee
  
>You can get a list of localized keywords with cucumber --i18n [LANG].
--------------------------------------------------------------------
keyword	         |   localized	            | more info, see       |
--------------------------------------------------------------------
name	         |   ‘English’	            |                      |
native	         |   ‘English’	            |                      |
encoding	     |   ‘UTF-8’	            |                      |
feature	         |   ‘Feature’	            | Feature Introduction |
background	     |   ‘Background’	        | Background           |
scenario	     |   ‘Scenario’	            | Feature Introduction |
scenario_outline |	‘Scenario Outline’	    | Scenario outlines    |
examples	     |   ‘Examples’/‘Scenarios’	| Scenario outlines    |
given	         |   ‘Given’	            | Given-When-Then      |
when	         |   ‘When’	                | Given-When-Then      |
then	         |   ‘Then’	                | Given-When-Then      |
and	             |   ‘And’	                | Given-When-Then      |
but	             |   ‘But’	                | Given-When-Then      |
--------------------------------------------------------------------

## SCENARIO:
>A scenario is a concrete example that illustrates a business rule.
 It consists of a list of steps.
>You can have as many steps as you like, but we recommend you keep the
 number at 3-5 per scenario. If they become longer than that they lose 
 their expressive power as specification and documentation.
>Scenarios follow the same pattern:
  1)Describe an initial context
  2)Describe an event
  3)Describe an expected outcome
This is done with steps.
 
## STEP DEFINITIONS :
>A step typically starts with Given, When or Then. If there are multiple
 Given or When steps underneath each other, you can use And or But.
>Cucumber does not differentiate between the keywords, but choosing the
 right one is important for the readability of the scenario as a whole.

# Given:
>Given steps are used to describe the initial context of the system
 ---the scene of the scenario. It is typically something that 
 happened in the past.
>When Cucumber executes a Given step it will configure the system to be in
 a well-defined state, such as creating and configuring objects or adding
 data to the test database.
>It's ok to have several Given steps (just use And or But for number 2 and
 upwards to make it more readable).

 #When:
 >When steps are used to describe an event, or an action. This can be a
 person interacting with the system, or it can be an event triggered by
 another system.
>It's strongly recommended you only have a single When step per scenario.
 If you feel compelled to add more it's usually a sign that you should
 split the scenario up in multiple scenarios. 

#Then
>Then steps are used to describe an expected outcome, or result.

#Background
>Occasionally you'll find yourself repeating the same Given steps in all
 of the scenarios in a feature file.
>Since it is repeated in every scenario it is an indication that those
 steps are not essential to describe the scenarios, they are incidental
 details.
>You can literally move such Given steps to the background by grouping
 them under a Background section before the first scenario:

Background:
  Given a $100 microwave was sold on 2015-11-03
  And today is 2015-11-18

#Scenario Outline:
>When you have a complex business rule with severable variable inputs or
 outputs you might end up creating several scenarios that only differ by
 their values.

 Let's take an example from feed planning for cattle and sheep:
 Scenario: feeding a small suckler cow
  Given the cow weighs 450 kg
  When we calculate the feeding requirements
  Then the energy should be 26500 MJ
  And the protein should be 215 kg

Scenario: feeding a medium suckler cow
  Given the cow weighs 500 kg
  When we calculate the feeding requirements
  Then the energy should be 29500 MJ
  And the protein should be 245 kg

# There are 2 more examples - I'm already bored

If there are many examples, this becomes tedious. 
We can simplify it with a Scenario Outline:

Scenario Outline: feeding a suckler cow
  Given the cow weighs <weight> kg
  When we calculate the feeding requirements
  Then the energy should be <energy> MJ
  And the protein should be <protein> kg

  Examples:
    | weight | energy | protein |
    |    450 |  26500 |     215 |
    |    500 |  29500 |     245 |
    |    575 |  31500 |     255 |
    |    600 |  37000 |     305 |

#Examples
>A Scenario Outline section is always followed by one or more Examples
 sections, which are a container for a table.
>The table must have a header row corresponding to the variables in the
 Scenario Outline steps.

#Scenario Outlines and UI
>Automating Scenario Outlines using UI automation such as Selenium
 WebDriver is considered a bad practice.
>The only good reason to use Scenario Outlines is to validate the
 implementation of business rule that behaves differently based on several
 input parameters.
>Validating a business rule through a UI is slow, and when there is a
 failure it is difficult to pinpoint where the error is.

#Step Arguments
>In some cases you might want to pass a larger chunk of text or a table of
 data to a step---something that doesn't fit on a single line.

#Doc Strings


>For this purpose Gherkin has Doc Strings and Data Tables.
