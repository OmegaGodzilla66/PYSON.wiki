### List of Functions ###

#### getData() ####
Required inputs: `filePath`, `name`<br>
Output: The item in the stored type with name `name` in file `filePath`<br>

#### getList() ####
Required inputs: `filePath`<br>
Output: A list of all datas in their respective types<br>

#### getDict() ####
Required inputs: `filepath`<br>
Output: A dict of {name : value} with all the pyson values from the file

#### write() ####
Required inputs: `filePath`, `name`, `type`, `value`<br>
Optional inputs: `mode` (default "a")<br>
Write a value to a pyson file

#### writeMultiple() ####
Required inputs: `filePath`, `data`<br>
Optional inputs: `mode` (default "a")<br>
Write a dict of name to value to a pyson file (automatically figures out the type)

#### updateData() ####
Required inputs: `filePath`, `name`, `data`<br>
Updates entry `name` to contain value `data`<br>
Output: Whether or not function call worked<br>

#### isCompatible() ####
Required inputs: `filePath`<br>
Outputs: Bool<br>
Checks if a file is compatible with .pyson file format. Returns True if so, returns False if not.<br>
