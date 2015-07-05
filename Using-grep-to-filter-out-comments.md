Using the freedom to add content here, I can provide an example use case based on the output of fmpvc to filter comments and todo lists out of the result via the unix commandline tool grep and piping some actions.

## Prerequisite

We expect you have generated a full scan of the xml report of a solution that can contain multiple fmp files.

You are on a unixish system (MacOSX, Linux) or have installed grep or better egrep on your system, available on the commandline.

The tree of the fmp_text directory may now look like this:

```
/fmp_text
├── Summary.txt
└── MyDatabase_fmp12.xml
    ├── Accounts.txt
    ├── CustomFunctions
    ├── CustomMenuSets
    ├── CustomMenus
    ├── ExtendedPrivileges.txt
    ├── ExternalDataSources.txt
    ├── FileAccess.txt
    ├── Layouts
    ├── Options.txt
    ├── PrivilegeSets.txt
    ├── Relationships.txt
    ├── Scripts
    │   ...
    │   └── [FolderPathToMyScript(s)]\ (id\ n).txt
    │   ...
    ├── Tables
    ├── Themes.txt
    └── ValueLists
```


## Challenge 1 - Script comments (History entries with datetimestamp, version, author)

We want to filter out all comments inside of scripts that follow a certain schema.

We need to generate a list of all History entries in comments that follow the schema. I use a a schema where every change of a script is listed in a single comment line like this:

```
yyyymmdd_hh-mm-ss v0.0.0 acsr : my comment text
```

Where the version string is not the version of the database but the release of the script and acsr is my developer user id. I use a hotkey to inject the datetime stamp into the script step input field.

**note**

You should take care that no other comments conflict with this schema. To catch comments inside of calculations you can modify this approach.

### How to grab the lines

We want to catch any Filemaker Scriptstep comment that starts with a ISO datetime stamp (any leading spaces allowed):

```" 20141mdd_*" # means Oct., Nov. or Dec. 2014```

or

```" 2015mmdd_*" # means any date in 2015```

Use the command:

```
cd ../[mypath]/fmp_text/ ## This will cleanup/shorten the path listed by the grep command
grep -r -p "#.*20141\|#.*20150" ./*_fmp12.xml/Scripts | grep -v -p "StepText:" > [MyOutputFile].txt
```

### What does the command do?

There are multiple command steps "piped" together to create the output.
The output of the first grep command is "piped" to the second grep command and the final result is "piped" into a text file.

1. the first grep command delivers all the full lines that match the expression. 
- The resulting lines start with the relative path to the file containing the line 
- and after a colon the content of the line.

2. Because we did not limit the fmpvc command to leave out the YAML part, the text files contain another occurence of the same comment but now with a prefix "ScriptStep:" anywhere in the line. These lines are useless, due they are wrapped around in an unpredictable way in the xml file and cannot be reconnected by grep. But fmpvc did that for us already. The second grep command does an inverse filter and removes all lines containing "ScriptStep:" from the output of step 1.

Now we have a text file that contains all the comments collected that match the schema.

## Challenge 2 - Script comments different schema (Sphinx style .. todo:: directive)

I use Sphinx http://sphinx-doc.org as a documentation generator for my software. Sphinx uses a directive to collect todo items in the docs that can be easily filtered out using a flag during compilation of the html output.

You can use the same markup to filter out those todo items using fmpvc and the following command. You need to keep the todo directive and the text of the item in one line.

### Sphinx todo directive markup

The Sphinx todo directive starts with a ".. todo::" at the beginning of a line. In Sphinx it can be continued by indented followong lines. But this makes parsing harder in our case. So we leave this out in the example.

```
cd ../[mypath]/fmp_text/ ## This will cleanup/shorten the path listed by the grep command
grep -r -p '.. todo::' ./*_fmp12.xml/Scripts | grep -v Text: > [mytodo].txt
```

The result is a list of all todos you commented in the scripts including the folderpath you used to organize that script.

## Postprocessing tipps

I use a Filemaker Solution to postprocess the resulting file into a developer report.
 
1. Use the "Insert from URL" script step to load the content into a global field and then into a variable.

2. Use a previously created table called e.g. "importlines" and insert every line into a record. Create line numbers by a autopopulated field, that can be reset after every import.

3. Postprocess every line to extract everything you need into seperate fields in the same record. You can use calculated fields or a script run.

4. If you display the line and the resulting fields side by side, you can fix syntax errors easily by hand.

Finally yo can export/import the result from the import buffer into the final place. Done!