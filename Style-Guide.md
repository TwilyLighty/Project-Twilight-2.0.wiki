## Basics

- Indentation
    - `*.txt`: 1 Tab
    - `*.yml`: 1 Space
- All files should end with a new line unless it's a `*.csv` file.
  ```
  # ...like this!
  
  ```

## Comment

All groups of hashes (`#`) at the start of a comment should be followed by one space.

### Header comments

```
# Level 1 Header #

## Level 2 Header ##

foo1 = {
	bar1 = baz1
}

## Level 2 Header ##

foo2= {
	bar2 = baz2
}

foo3 = {
	bar3 = baz3
}

# Level 1 Header #

foo4 = {
	bar4 = baz4
}

```

```
l_english:
 # Things are ...#
 foo1: "Foo1"
 foo2: "Foo2"
 foo3: "Foo3"

 # ... a little bit different ... #

 ## ... for the loc files ##
 bar1: "bar1"
 bar2: "bar2"
 bar3: "bar3"

```

### Documentation comments

Prioritize documentation comments over line comments.

```
# File-wide documentation comments
# goes here at the top

## Header ##
# Header comments and typical doc comments should be separated
# ...unless it's a header-wide doc comment like this!

# A documentation comment starts
# right above the code block
foo = {
	bar = baz
}

```

### Block comments

```
foo1 = bar1

# A typical block comment
# should look like this,
# separated from the rest

foo2 = bar2
```

### Line comments

```
foo = bar  # A line comment starts after two spaces
```

```
foo = bar__# See?
```