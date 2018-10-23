############################# General Points #############################
### 1. Installation as MAVEN Dependency.
    If you are going to use the lambda expressions API to write the Step
    Definitions, you need:
```
`    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-java8</artifactId>
        <version>2.3.1</version>
        <scope>test</scope>
    </dependency>    `
```    
    Otherwise, to write them using annotated methods, you need:
```
    `<dependency> 
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-java</artifactId>
        <version>2.3.1</version>
        <scope>test</scope>
    </dependency>`
   ``` 
    While it's not required, we strongly recommend you include one of the 
    Dependency Injection modules as well. This allows you to share state 
    between Step Definitions without resorting to static variables 
    (a common source of flickering scenarios).
    Spring Dependency
```
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-spring</artifactId>
        <version>2.3.1</version>
        <scope>test</scope>
    </dependency>
 ```   
### 2. Running Cucumber : There are several ways to run scenarios with 
   Cucumber-JVM:
    1. JUnit Runner:
      The JUnit runner uses the JUnit framework to run Cucumber. 
      All you need is a single empty class with an annotation:
     ``` 
      `package sample.bdd.cucumber;`
      `import cucumber.api.junit.Cucumber;`
      `import org.junit.runner.RunWith;`
      `@RunWith(Cucumber.class)`
      `public class LaunchBDD {`
      `}`
    ```  
    To use the JUnit runner you need to add the following dependencies:
```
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
    ```
  2. CLI Runner
      The Command-Line Interface Runner (CLI Runner) is an executable Java
      class that can be run from the command-line, or from any build tool
      such as Gradle or Ant.
      ```
      java cucumber.api.cli.Main
      ```
      This behaves similarly to the cucumber command from Cucumber-Ruby. 
      Run it with --help to see what the options are:
      ```
      java cucumber.api.cli.Main --help
      ```
   3. Android Runner
    
   4. Third party runners:
    IntelliJ IDEA and Eclipse have plugins that can run scenarios from 
    within an IDE:

    IntelliJ IDEA(https://www.jetbrains.com/help/idea/cucumber.html)
    Cucumber-Eclipse(https://github.com/cucumber/cucumber-eclipse)
    
### 3. Configuration
   Cucumber has a set of configuration options that can be passed to 
   each runner. 
   1. Configuration options can be passed to the CLI Runner on the 
   command-line. For example:
```
   java cucumber.api.cli.Main --version
   ```
   2. The JUnit Runner and Android Runner can also pick up configuration
   options defined via the @CucumberOptions annotation.
   For example,
```
   @CucumberOptions(plugin = {"pretty", "html:target/cucumber"})
```
   Used the two formatter plugins pretty and html,
   ``` 
   @CucumberOptions(
    features = { "src/test/resources/features" }, 
    glue = { "sample.bdd.cucumber" },
    tags = { "~@wip", "~@not-implemented", "@test" },        
    plugin = { "tzatziki.analysis.exec.gson.JsonEmitterReport:target/test", 
        "json:target/cucumber.json" }, 
    strict = true
    )
    ```
    cucumber look for .feature file at src/test/resources/features. 
    Default location of .feature file at declared pacakge directory. 
    Example
    if LaunchBDD is having package sample.bdd.cucumber then error will
    No features found at [classpath:sample/bdd/cucumber]
    
   
   3. Configuration options can also be overridden and passed to any of the
   runners via the cucumber.options Java system property. 
   For example,
   mvn test -Dcucumber.options="--tags @smoke"
   
### 4. Step Definitions:
  If you use the cucumber-java8 module, you can write the Step Definitions
  using lambdas:
```
    package foo;
    import cucumber.api.java8.En;
    public class MyStepdefs implements En {
        public MyStepdefs() {
            Given("I have (\\d+) cukes in my belly", (Integer cukes) -> {
                System.out.format("Cukes: %n\n", cukes);
            });
        }
    }
    ```
    Annotated methods (Java 6 and onwards)
    If you use the cucumber-java module, you can write them using 
    annotated methods:
```
    package foo;
    public class MyStepdefs {
        @Given("I have (\\d+) cukes in my belly")
        public void I_have_cukes_in_my_belly(int cukes) {
            System.out.format("Cukes: %n\n", cukes);
        }
    } 
```       
    
########################### Reference Document ###########################

### Gherkin:
   Cucumber executes your .feature files, and those files contain 
   executable specifications written in a language called Gherkin 
   
   Gherkin is plain-text English (or one of 60+ other languages) with a 
   little extra structure. Gherkin is designed to be easy to learn by 
   non-programmers, yet structured enough to allow concise description 
   of examples to illustrate business rules in most real-world domains.
   
   Here is a sample Gherkin document:
```
    Feature: Refund item

    Scenario: Jeff returns a faulty microwave
      Given Jeff has bought a microwave for $100
      And he has a receipt
      When he returns the microwave
      Then Jeff should be refunded $100
   ```   
    In Gherkin, each line that isn't blank has to start with a Gherkin 
    keyword, followed by any text you like. The main keywords are:
```
    Feature
    Scenario
    Given, When, Then, And, But (Steps)
    Background
    Scenario Outline
    Examples
    ```
    There are a few extra keywords as well:
```
    """ (Doc Strings)
    | (Data Tables)
    @ (Tags)
    # (Comments)
  ```  
### Feature:
 Every .feature file conventionally consists of a single feature.
 
 A feature has three basic elements---
```
 the Feature: keyword, 
 a name (on the same line) 
 and an optional (but highly recommended) description that can 
 span multiple lines.
 ```
 Cucumber does not care about the name or the description---the purpose is
 simply to provide a place where you can document important aspects of the
 feature, such as a brief explanation and a list of business rules 
 (general acceptance criteria).

 Here is an example:
 ```
 Feature: Refund item

  Sales assistants should be able to refund customers' purchases.
  This is required by the law, and is also essential in order to
  keep customers happy.

  Rules:
  - Customer must present proof of purchase
  - Purchase must be less than 30 days ago
```
 In addition to a name and a description, features contain a list of 
 Scenarios or Scenario Outlines / Examples, and an optional Background.

### LANGUAGE DETAILS
 A # language: header on the first line of a feature file tells 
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
  
 You can use tagging to group features and scenarios together independent
  of your file and directory structure.  
 
 Every scenario consists of a list of steps, which must start with one of
  the keywords Given, When, Then, But or And. Cucumber treats them all the
  same, but you shouldn’t. 
  Here is an example:
```
 #language: fr  
 Feature: Serve coffee
  Coffee should not be served until paid for
  Coffee should not be served until the button has been pressed
  If there is no coffee left then money should be refunded

Scenario: Buy last coffee
  Given there are 1 coffees left in the machine
  And I have deposited 1$
  When I press the coffee button
  Then I should be served a coffee
  ```
You can get a list of localized keywords with command:
```
cucumber --i18n [LANG].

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
```
### Descriptions
 Some parts of Gherkin documents do not have to start with a keyword.
 
 On the lines following a Feature, Scenario, Scenario Outline or Examples
 you can write anything you like, as long as no line starts with a key a
 keyword.
 
### SCENARIO
 A scenario is a concrete example that illustrates a business rule.
 It consists of a list of steps.
 
 You can have as many steps as you like, but we recommend you keep the
 number at 3-5 per scenario. If they become longer than that they lose 
 their expressive power as specification and documentation.
 
 Scenarios follow the same pattern:
  1. Describe an initial context
  2. Describe an event
  3. Describe an expected outcome
 This is done with steps.
 
### Steps
 A step typically starts with Given, When or Then. If there are multiple
 Given or When steps underneath each other, you can use And or But.
 
 Cucumber does not differentiate between the keywords, but choosing the
 right one is important for the readability of the scenario as a whole.

### Given
 Given steps are used to describe the initial context of the system
 ---the scene of the scenario. It is typically something that 
 happened in the past.
 
 When Cucumber executes a Given step it will configure the system to be in
 a well-defined state, such as creating and configuring objects or adding
 data to the test database.
 
 It's ok to have several Given steps (just use And or But for number 2 and
 upwards to make it more readable).

### When
 When steps are used to describe an event, or an action. This can be a
 person interacting with the system, or it can be an event triggered by
 another system.
 
 It's strongly recommended you only have a single When step per scenario.
 If you feel compelled to add more it's usually a sign that you should
 split the scenario up in multiple scenarios. 

### Then
 Then steps are used to describe an expected outcome, or result.

### Background
 Occasionally you'll find yourself repeating the same Given steps in all
 of the scenarios in a feature file.
 
 Since it is repeated in every scenario it is an indication that those
 steps are not essential to describe the scenarios, they are incidental
 details.
 
 You can literally move such Given steps to the background by grouping
 them under a Background section before the first scenario:
```
Background:
  Given a $100 microwave was sold on 2015-11-03
  And today is 2015-11-18
```
### Scenario Outline
 When you have a complex business rule with severable variable inputs or
 outputs you might end up creating several scenarios that only differ by
 their values.

 Let's take an example from feed planning for cattle and sheep:
```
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
```
There are 2 more examples - I'm already bored

If there are many examples, this becomes tedious. 
We can simplify it with a Scenario Outline:
```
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
```
### Examples
 A Scenario Outline section is always followed by one or more Examples
 sections, which are a container for a table.
 
 The table must have a header row corresponding to the variables in the
 Scenario Outline steps.

### Scenario Outlines and UI
 Automating Scenario Outlines using UI automation such as Selenium
 WebDriver is considered a bad practice.
 
 The only good reason to use Scenario Outlines is to validate the
 implementation of business rule that behaves differently based on several
 input parameters.
 
 Validating a business rule through a UI is slow, and when there is a
 failure it is difficult to pinpoint where the error is.

### Step Arguments
 In some cases you might want to pass a larger chunk of text or a table of
 data to a step---something that doesn't fit on a single line.
 For this purpose Gherkin has Doc Strings and Data Tables.

### Doc Strings
 Doc Strings are handy for passing a larger piece of text to a step
 definition.
 The text should be offset by delimiters consisting of three double-quote
 marks on lines of their own:
 
 Given a blog post named "Random" with Markdown body
  ```
  Some Title, Eh?
  ===============
  Here is the first paragraph of my blog post. Lorem ipsum dolor sit amet,
  consectetur adipiscing elit.
  ```

  In your Step Definition, there’s no need to find this text and match it
  in your pattern. It will automatically be passed as the last parameter
  in the step definition.
  Indentation of the opening """ is unimportant, although common practice
  is two spaces in from the enclosing step. The indentation inside the 
  triple quotes, however, is significant. Each line of the Doc String will
  be de-indented according to the opening """. Indentation beyond the 
  column of the opening """ will therefore be preserved.
  
### Data Tables
 Data Tables are handy for passing a list of values to a step definition:
```
Given the following users exist:
  | name   | email              | twitter         |
  | Aslak  | aslak@cucumber.io  | @aslak_hellesoy |
  | Julien | julien@cucumber.io | @jbpros         |
  | Matt   | matt@cucumber.io   | @mattwynne      |
```  
 Just like Doc Strings, Data Tables will be passed to the Step Definition
 as the last argument.The type of this argument will be DataTable. 

### Tags
 Tags are a way to group Scenarios. They are @-prefixed strings and you can
 place as many tags as you like above Feature, Scenario, Scenario Outline 
 or Examples keywords.Space character are invalid in tags and may separate
 them.

 Tags are inherited from parent elements. For example, if you place a tag
 above a Feature, all scenarios in that feature will get that tag.

 Similarly, if you place a tag above a Scenario Outline or Examples keyword,
 all scenarios derived from examples rows will inherit the tags.

 You can tell Cucumber to only run scenarios with certain tags, or to 
 exclude scenarios with certain tags.

### Comments
 Gherkin provides lots of places to document your features and scenarios. 
 The preferred place is descriptions. Choosing good names is also useful.
 
 If none of these places suit you, you can start a line with a # to tell 
 Cucumber that the remainder of the line is a comment, and shouldn't be 
 executed.
 
### Step Definitions
 Cucumber doesn't know how to execute your scenarios out-of-the-box. It 
 needs Step Definitions to translate plain text Gherkin steps into actions
 that will interact with the system.
 
 When Cucumber executes a Step in a Scenario it will look for a matching 
 Step Definition to execute.
 
 A Step Definition is a small piece of code with a pattern attached to it.
 
 Cucumber does not differentiate between the five step keywords Given, 
 When, Then, And and But
 
 To understand how Step Definitions work, consider the following Scenario:
 ```
 Scenario: Some cukes
  Given I have 48 cukes in my belly
  
 The I have 48 cukes in my belly part of the step (the text following the
 Given keyword) will match the Step Definition below:
 
 @Given("I have (\\d+) cukes in my belly")
 public void I_have_cukes_in_my_belly(int cukes){
   System.out.format("Cukes: %n\n", cukes);
 }
```
 matching string instead of digit.
 ```
 Scenario: Some cukes
  Given I have forty eight cukes in my belly
 
 @Given("I have (.*) cukes in my belly")
 public void I_have_cukes_in_my_belly(String cukes){
   System.out.println("Cukes: "+ cukes);
 }
 ```
```
 One-dimensional lists
    The simplest way to pass a List<String> to a step definition is to use
    commas:
    Given the following animals: cow, horse, sheep
    
    Simply declare the argument as a List<String>:

    @Given("the following animals: (.*)")
    public void the_following_animals(List<String> animals) {
    }
    
    See the @Delimiter annotation for details about how to define a
    delimiter different than ,.

    If you prefer to use a Data Table to define a list you can do that too:

    Given the following animals:
      | cow   |
      | horse |
      | sheep |
    Simply declare the argument as a List<String> (
    but do not define a capture group in the pattern):

    @Given("the following animals:")
    public void the_following_animals(List<String> animals) {
    }
    In this case, the DataTable is automatically flattened to a 
    List<String> by Cucumber (using DataTable.asList(String.class))
    before invoking the step definition.
```
### Reports
 Cucumber can report results in several different formats, using formatter
 plugins. The available formatters plugins are:
 
 Pretty :Prints the Gherkin source to STDOUT along with additional colours
        and stack traces for errors.
 HTML : Generates a HTML file, suitable for publishing.
 JSON : Generates a JSON file, suitable for post-processing to generate
        custom reports.
 Progress : This report prints results to STDOUT, one character at a time.
 Usage : Prints statistics to STDOUT. Programmers may find it useful to 
         find slow or unused Step Definitions
 JUnit : Generates XML files just like Apache Ant’s junitreport task. This
         XML format is understood by most Continuous Integration servers,
         who will use it to generate visual reports.
 Rerun : The rerun report is a file that lists the location of failed 
         Scenarios. This can be picked up by subsequent Cucumber runs:

## Databases and State
### State
 It's important to prevent state created by one scenario to leak into the
 next. Leaking state makes your scenarios brittle and very difficult to 
 run in isolation.
 
 Avoid using global or static variables.

 Make sure you clean your database between scenarios.
 
### Databases:
 The recommended approach to clean a database between scenarios is to use 
 a Before Hook to remove all data before a scenario starts.
 
 This is usually better than using an After Hook as it allows you to 
 perform a post-mortem inspection of the database in case a scenario fails.
 
### Transactions:
 You can wrap a transaction (if your database supports it) around each 
 Scenario.
 
 (This might lead to faster scenarios, but it comes at a cost. 
 You won't be able to perform a post-mortem, and you won't be 
 able to use browser automation).
 
 You simply tell Cucumber to start a transaction in a Before Hook
 and roll it back in an After Hook.
 
 This is such a common thing to do that several Cucumber extensions
 provide ready-to-use Tagged Hooks using a tag named @txn.
 
 To enable it you have to tag every Feature or Scenario that needs 
 transactions with @txn:
``` 
@txn
Feature: Let's write a lot of stuff to the DB

  Scenario: I clean up after myself
    Given I write to the DB

  Scenario: And so do I!
    Given I write to the DB
 ```   
### Using JUnit and Spring
 The cucumber-spring module contains @txn hooks in the cucumber.api.spring
 package.
 
 This package isn't on your glue path by default, so you have to add it 
 yourself in your Configuration Options.
 ```
 @RunWith(Cucumber.class)
 @CucumberOptions(glue = {"your.own.glue.code", "cucumber.api.spring"})
 public class LaunchBDD {
 }
```    
 