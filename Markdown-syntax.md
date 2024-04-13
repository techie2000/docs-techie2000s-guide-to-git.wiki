# Headings

# A first-level heading
## A second-level heading
### A third-level heading
#### A fourth-level heading

# Styling
<details>
  <summary>Styling examples</summary>

  | example output                           | syntax                                     |
  | ---------------------------------------- | ------------------------------------------ |
  | This is regular text                     | `This is regular text`                     | 
  | **This is bold text**                    | `**This is bold text**`                    |
  | _This is italic text_                    | `_This is italic text_`                    |
  | **This is bold with _spot italic text_** | `**This is bold with _spot italic text_**` |
  | ~This is strikethrough text~             | `~This is strikethrough text~`             |
  | This is <sub>subscript</sub> text        | `This is <sub>subscript</sub> text`        |
  | This is <sup>superscript</sup> text      | `This is <sup>superscript</sup> text`      |

</details>

# Quoting

> This is quoted text `> This is quoted text`

## Quoting code
This is quoting a small (one line) codeblock ```` ``` code snippet goes here ```  ````

The below is a multi-line codeblock - similar syntax to a small codeblock, but put the ```` ``` ```` that surrounds the codeblock on separate line either side of the codeblock itself.

````
```
cd ~
mkdir mydocs
ls -l
```
````

### Code with syntax highlighting

#### java

<details>
  <summary>java example</summary>

  simply use ```` ```java```` on the opening line

  ````
  ```java
  public class HelloWorld {
      public static void main(String[] args) {
          System.out.println("Hello, World!");
      }
  }
  ```
  ````

  ```java
  public class HelloWorld {
      public static void main(String[] args) {
          System.out.println("Hello, World!");
      }
  }
  ```

</details>


#### ruby

<details>
  <summary>ruby example</summary>

  simply use ```` ```ruby ```` on the opening line

  ````
  ```ruby
  def greet(name)
    puts "Hello, #{name}!"
  end
  greet("Alice")
  greet("Bob")| Define a greeting function and call it with different names |
  ```
  ````

  ```ruby
  def greet(name)
    puts "Hello, #{name}!"
  end
  greet("Alice")
  greet("Bob")| Define a greeting function and call it with different names |
  ```

</details>


#### sql

<details>
  <summary>sql example</summary>

  ````
  ```sql
  SELECT * FROM Employees;
  ```
  ````

  simply use ```` ```sql ```` on the opening line

  ```sql
  SELECT * FROM Employees;
  ```
</details>


#### t-sql

<details>
  <summary>t-sql example</summary>

  simply use ```` ```tsql ```` on the opening line

  ````
  ```tsql
  CREATE PROCEDURE CalculateAvgSalary
  AS
  BEGIN
    SELECT Department, AVG(Salary) AS AvgSalary
    FROM Employees
    GROUP BY Department;
  END;
  ```
  ````

  ```tsql
  CREATE PROCEDURE CalculateAvgSalary
  AS
  BEGIN
    SELECT Department, AVG(Salary) AS AvgSalary
    FROM Employees
    GROUP BY Department;
  END;
  ```

</details>
