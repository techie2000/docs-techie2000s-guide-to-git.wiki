# Headings

<details>
  <summary>Heading examples</summary>

  # A first-level heading
  ## A second-level heading
  ### A third-level heading
  #### A fourth-level heading

</details>

# Styling text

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


<details>
  <summary>Quoting</summary>

  > This is quoted text `> This is quoted text`

</details>


<details>
  <summary>Quoting Code</summary>

  This is quoting a small (one line) codeblock ```` `code snippet goes here`  ````

   The below is a multi-line codeblock - similar syntax to a small codeblock, but put the ```` ``` ```` that surrounds the codeblock on separate line either side of the codeblock itself.


  ````
  ```
  cd ~
  mkdir mydocs
  ls -l
  ```
  ````

  ```
  cd ~
  mkdir mydocs
  ls -l
  ```

</details>


<details>
  <summary>Code with syntax highlighting</summary>

  simply use ```` ```codetype ```` on the opening line


  ## java

  <details>
    <summary>example</summary>

    ```java
    public class HelloWorld {
        public static void main(String[] args) {
            System.out.println("Hello, World!");
        }
    }
    ```

  ```java
  public class HelloWorld {
      public static void main(String[] args) {
          System.out.println("Hello, World!");
      }
  }
  ```

  </details>


  ## ruby

  <details>
    <summary>example</summary>

    ```ruby
    def greet(name)
      puts "Hello, #{name}!"
    end
    greet("Alice")
    greet("Bob")| Define a greeting function and call it with different names |
    ```

  ```ruby
  def greet(name)
    puts "Hello, #{name}!"
  end
  greet("Alice")
  greet("Bob")| Define a greeting function and call it with different names |
  ```

  </details>


  ## sql

  <details>
    <summary>example</summary>

    ```sql
    SELECT * FROM Employees;
    ```

  ```sql
  SELECT * FROM Employees;
  ```

  </details>


  ## t-sql

  <details>
    <summary>example</summary>

    ```tsql
    CREATE PROCEDURE CalculateAvgSalary
    AS
    BEGIN
      SELECT Department, AVG(Salary) AS AvgSalary
      FROM Employees
      GROUP BY Department;
    END;
    ```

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

</details>


# Tables

<details>
  <summary>Table examples</summary>

  | Left-aligned                           |              Center-aligned              |                          Right-aligned |
  | :---                                   |                   :---:                  |                                   ---: |
  | put `:---` in the 2nd row of the table | put `:---: ` in the 2nd row of the table | put `---:` in the 2nd row of the table |
  | content 2                              | content 4                                | content 6                              |
  | content A                              | content B                                | content C                              |
  | **bold**                               | `**bold**`                               | styling                                |
  | _italic_                               | `_italic_`                               | styling                                |
  | `code`                                 | `` `code` ``                             | styling                                |

</details>

# To Do lists

<details>
  <summary>To Do examples</summary>

  - [x] #739 `- [x] #739`
  - [ ] https://github.com/techie2000/docs-techie2000s-guide-to-git/issues/1 `- [ ] https://github.com/techie2000/docs-techie2000s-guide-to-git/issues/1`
  - [ ] You can use emoji's too :tada: `- [ ] You can use emoji's too :tada:`

</details>