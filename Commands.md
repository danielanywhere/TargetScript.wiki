# Commands
TargetScript supports a number of commands, all of which are inserted inline in the text template.

This article covers the use and operation of each command.

## AAn Command
**Description**: Replace the template with an indefinite article matching the parameter.<br />
**Syntax**: {AAn(_expression_)}

**Example**:
<blockquote><pre>
{ValueSet(v1:apple)}
{ValueSet(v2:spoon)}
Please pass {AAn({v1})} {v1} and {AAn({v2})} {v2}.
</pre></blockquote>

**Result**:
<blockquote><pre>
Please pass an apple and a spoon.
</pre></blockquote>
<hr>

## ClearRenderedContent Command
**Description**: Clear all of the content that has been rendered to this point.<br />
**Syntax**: {ClearRenderedContent()}

**Example**:
<blockquote><pre>
Previous content.
{ClearRenderedContent()}
Next content.
</pre></blockquote>

**Result**:
<blockquote><pre>
Next content.
</pre></blockquote>
<hr>

## ConditionStart / ConditionEnd Commands
**Description**: Start and end a conditional area that will only be included when the _expression_ is true.<br />
**Syntax**:
{ConditionStart(name:_name_;expression:_expression_)}
{ConditionEnd(name:_name_)}

**Example**:
<blockquote><pre>
{ValueSet(running:0)}
{ConditionStart(name:runningBefore;expression:{running}=1)}
The item was running the first time.
{ConditionEnd(name:runningBefore)}
{ValueSet(running:1)}
{ConditionStart(name:runningAfter;expression:{running}=1)}
The item was running the second time.
{ConditionEnd(name:runningAfter)}
</pre></blockquote>

**Result**:
<blockquote><pre>
The item was running the second time.
</pre></blockquote>

<hr>

## ConfigHas Command
**Description**: Return **true** or **false** indicating whether the configuration table contains the specified variable.<br />
**Syntax**: {ConfigHas(_expression_)}

**Examaple**:
<blockquote><pre>
{ConfigSet(BackupLocation:C:\Temp\Filename.bak)}
Backup location is {IIF({ConfigHas(BackupLocation)},,not )}set.
</pre></blockquote>

**Result**:
<blockquote><pre>
Backup location is set.
</pre></blockquote>

<hr>

## ConfigSet Command
**Description**: Set a value in the configuration table.<br />
**Syntax**: {ConfigSet(_name_:_value_)}

**Example**:
<blockquote><pre>
{ConfigSet(Headquarters:Seattle)}
Please report to the {Headquarters} office.
</pre></blockquote>

**Result**:
<blockquote><pre>
Please report to the Seattle office.
</pre></blockquote>

<hr>

## DecIndent Command
**Description**: Decrement the current indent level.<br />
**Syntax**: {DecIndent}

**Example**:
<blockquote><pre>
{IncIndent}
Indented line.
{DecIndent}
Non-indented line.
</pre></blockquote>

**Result**:
<blockquote><pre>
  Indented line.
Non-indented line.
</pre></blockquote>

<hr>

## EntryHas Command
**Description**: Return **true** or **false** based upon whether the currently selected metadata entry has a field value of the specified name.<br />
**Syntax**: {EntryHas(_expression_)}

**Example**:
<blockquote><pre>
{ConditionStart(name:entry;expression:{EntryHas(Name)})}
The entry has a name field.
{ConditionEnd(name:entry)}
</pre></blockquote>

**Result**:
<blockquote><pre>
The entry has a name field.
</pre></blockquote>

<hr>

## GetComponentCount Command
**Description**: Return the count of loaded component pages in this session.<br />
**Syntax**: {GetComponentCount()}

**Example**:
<blockquote><pre>
The following {GetComponentCount()} modules are built sequentially.
</pre></blockquote>

**Result**:
<blockquote><pre>
The following 5 modules are built sequentially.
</pre></blockquote>

<hr>

## GetEntryCount Command
**Description**: Return the count of metadata entries present on the currently selected component.<br />
**Syntax**: {GetEntryCount()}

**Example**:
<blockquote><pre>
There are {GetEntryCount()} metadata fields defined for this component.
</pre></blockquote>

**Result**:
<blockquote><pre>
There are 12 metadata fields defined for this component.
</pre></blockquote>

<hr>

## GetEntryNames Command
**Description**: Return the delimited list of metadata entry names for the currently selected component.<br />
**Syntax**: {GetEntryNames()}

**Example**:
<blockquote><pre>
The currently selected component is {ObjectName}.
The entries available for this component are {GetEntryNames()}.
</pre></blockquote>

**Result**:
<blockquote><pre>
The currently selected component is Account.
The entries available for this component are AccountID, FirstName, LastName.
</pre></blockquote>

<hr>

## IIF Command
**Description**: Evaluate _expression_ then replace with _trueContent_ if true, or _falseContent_ if false.<br />
**Syntax**: {IIF(_expression_,_trueContent_,_falseContent_)}

**Example:**
<blockquote><pre>
{ValueSet(var:true)}
The answer is {IIF(var,yes,no)}.
</pre></blockquote>

**Result:**
<blockquote><pre>
The answer is yes.
</pre></blockquote>
<hr>

## IncIndent Command
**Description**: Increment the current indent level.<br />
**Syntax**: {IncIndent}

**Example**:
<blockquote><pre>
{IncIndent}
Indented line.
{DecIndent}
Non-indented line.
</pre></blockquote>

**Result**:
<blockquote><pre>
  Indented line.
Non-indented line.
</pre></blockquote>

<hr>

## Include Command
**Description**: Include other template content at this line of the template loaded in memory.<br />
**Syntax**: {Include(_absolute-or-relative-filename_)}

**Example**:
<blockquote><pre>
Area prior to include...
{Include(../sql/ConstraintSection.json)}
Area following include...
</pre></blockquote>

**Result**:
<blockquote><pre>
Area prior to include...
Line 1 from reusable constraint section.
...
Line n from reusable constraint section.
Area following include...
</pre></blockquote>

<hr>

## Instr Command
**Description**: Return a 1-based value indicating whether and where a _substring_ is located within the _mainstring_. If _substring_ is not found, the result is 0.<br />
**Syntax**: {Instr(_mainstring_,_substring_)}

**Example**:
<blockquote><pre>
There is {IIF({Instr(team,I)}>0,,no )}I in team.
</pre></blockquote>

**Result**:
<blockquote><pre>
There is no I in team.
</pre></blockquote>

<hr>

## Length Command
**Description**: Return the length of the text represented in _expression_.<br />
**Syntax**: {Length(_expression_)}

**Example**:
<blockquote><pre>
{ValueSet(soup:alphabet)}
The length of {{soup}} is {Length({soup})}.
The length of alphabet is {Length(alphabet)}.
</pre></blockquote>

**Result**:
<blockquote><pre>
The length of {soup} is 8.
The length of alphabet is 8.
</pre></blockquote>

<hr>

## LoopStart / LoopEnd Commands
**Description**: Start and end loop placeholders.<br />
**Syntax**:
{LoopStart(_parameterName_:_parameterValue_;...;_parameterName_:_parameterValue_)}
Parameters:
 - **Expression**: Optional. A boolean logical expression that will evaluate to true for each component or entry that is to be included in the rendered output.
 - **Level**: The analysis level upon which to focus. Current choices are **Component** and **Entry**.
 - **Name**: The name of the loop. Use the same name for matching LoopStart and LoopEnd.
 - **Source** (optional): The source of the components or entries, expressed as a delimited list of names.

**More Information**:
Handling of metadata-based loops constitute a major segment of the productivity potential available in TargetScript. In many cases, you will iterate through all matching entries of all loaded components in each of a number of different templates.

**Example**:
<blockquote><pre>
{LoopStart(name:components;level:component)}
On the {ComponentName} page, we have the data fields:
{LoopStart(name:entries;level:entry;expression:(NOT {IsLast}) AND [IsData]=1)}
 [Name].
{LoopEnd(name:entries)}
{LoopEnd(name:components)}
</pre></blockquote>

**Result**:
<blockquote><pre>
On the AccountItem page, we have the data fields:
 AccountID.
 AccountTicket.
 BranchID.
On the BranchItem page, we have the data fields:
 BranchID.
 BranchTicket.
 BranchName.
On the CustomerItem page, we have the data fields:
 CustomerID.
 CustomerTicket.
 FirstName.
 LastName.
On the EmployeeItem page, we have the data fields:
 EmployeeID.
 EmployeeTicket.
 FirstName.
 LastName.
</pre></blockquote>

<hr>

## Lower Command
**Description**: Return the lowercase version of _expression_.<br />
**Syntax**: {Lower(_expression_)}

**Example**:
<blockquote><pre>
No, he replied, I {Lower(AM NOT SHOUTING)}...
</pre></blockquote>

**Result**:
<blockquote><pre>
No, he replied, I am not shouting...
</pre></blockquote>

<hr>

## NodeHas Command
**Description**: Return **true** or **false** based upon whether or not the current template node has a value of the specified name defined.<br />
**Syntax**: {NodeHas(_expression_)}

**Example**:
<blockquote><pre>
{ValueSet(immediate:1)}
Immediate was {IIF({NodeHas(immediate)},,not )}set.
</pre></blockquote>

**Result**:
<blockquote><pre>
Immediate was set.
</pre></blockquote>

<hr>


## ObjectHas Command
**Description**: Return **true** or **false** based upon whether or not the current component has a value of the specified name defined.<br />
**Syntax**: {ObjectHas(_expression_)}

**Example**:
<blockquote><pre>
{LoopStart(name:only1component;level:component;expression:[Name]=accountitem)}
{IIF({ObjectHas(DisplayName)},DisplayName is [DisplayName],No DisplayName found)}.
{LoopEnd(name:only1component)}
</pre></blockquote>

**Result**:
<blockquote><pre>
DisplayName is Account.
</pre></blockquote>

<hr>

## Plural Command
**Description**: Return the plural version of _expression_.<br />
**Syntax**: {Plural(_expression_)}

**Example**:
<blockquote><pre>
On the table sits a bowl of 47 {Plural(candy)}.
</pre></blockquote>

**Result**:
<blockquote><pre>
On the table sits a bowl of 47 candies.
</pre></blockquote>

<hr>

## Print Command
**Description**: Print the content of _expression_ to the console.<br />
**Syntax**: {Print(_expression_)}

**Example**:
<blockquote><pre>
{ValueSet(Filename:C:\Temp\Output.cpp)}
{Print(Current Filename: {Filename})}
</pre></blockquote>

**Result**:
<blockquote><pre>
C:\>Current Filename: C:\Temp\Output.cpp
</pre></blockquote>

<hr>

## SaveFile Command
**Description**: Save the rendered output to the absolute or relative filename specified in _expression_.<br />
**Syntax**: {SaveFile(_expression_)}

**Example**:
<blockquote><pre>
This is previous content...
{ClearRenderedContent()}
This line should be the only entry in the file...
{SaveFile(output/{TemplateName}Output.txt)}
</pre></blockquote>

**Resulting file content**:
<blockquote><pre>
This line should be the only entry in the file...
</pre></blockquote>

<hr>

## Sort Command
**Description**: Return the delimited string list specified in _expression_ as a delimited list sorted in ascending order.<br />
**Syntax**: {Sort(_expression_)}

**Example**:
<blockquote><pre>
{ValueSet(items:one,two,three,four,five)}
My list is {Sort({items})}.
</pre></blockquote>

**Result**:
<blockquote><pre>
My list is five,four,one,three,two.
</pre></blockquote>

<hr>

## SortDesc Command
**Description**: Return the delimited string list specified in _expression_ as a delimited list sorted in descending order.<br />
**Syntax**: {SortDesc(_expression_)}

**Example**:
<blockquote><pre>
{ValueSet(items:one,two,three,four,five)}
My list is {SortDesc({items})}.
</pre></blockquote>

**Result**:
<blockquote><pre>
My list is two,three,one,four,five.
</pre></blockquote>

<hr>

## SpaceTo Command
**Description**: Create a space to the specified place on the string.<br />
**Syntax**: {SpaceTo(_expression_)}

**Example**:
<blockquote><pre>
My symbol is at 32 {SpaceTo(32)}*
</pre></blockquote>

**Result**:
<blockquote><pre>
My symbol is at 32             *
</pre></blockquote>

<hr>

## SqlType Command
**Description**: Return the SQL data type name corresponding to the general data type name provided in _expression_.<br />
**Syntax**: {SqlType(_expression_)}

**Example**:
<blockquote><pre>
DECLARE myvar {SqlType(boolean)};
</pre></blockquote>

**Result**:
<blockquote><pre>
DECLARE myvar bit;
</pre></blockquote>

<hr>

## Tab Command
**Description**: Insert the number of consecutive tab characters specified in _expression_.<br />
**Syntax**: {Tab(_expression_)}

**Example**:
<blockquote><pre>
{Tab(3)}This is manually indented.
</pre></blockquote>

**Result**:
<blockquote><pre>
\t\t\tThis is manually indented.
</pre></blockquote>

<hr>

## Upper Command
**Description**: Return the upper-case version of _expression_.<br />
**Syntax**: {Upper(_expression_)}

**Example**:
<blockquote><pre>
Yes, he politely replied, I {Upper(am shouting)}.
</pre></blockquote>

**Result**:
<blockquote><pre>
Yes he politely replied, I AM SHOUTING.
</pre></blockquote>

<hr>

## ValueSet Command
**Description**: Set the named value of the current parent node in the chain to the _value_ specified. If the current node has no parent levels, set the value of the specified name in the loaded configuration tables.<br />
**Syntax**: {ValueSet(_name_:_value_)}

**Example**:
<blockquote><pre>
{ValueSet(Filename:Temp.txt)}
{Print(Current file: {Filename})}
</pre></blockquote>

**Result**:
<blockquote><pre>
C:\>Current file: Temp.txt
</pre></blockquote>

<hr>
