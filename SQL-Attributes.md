# SQL Attributes

<table>
  <tr>
    <th><b>Attribute</b></th>
    <th><b>Attaches To</b></th>
    <th><b>Parameters</b></th>
    <th><b>Usage</b></th>
  </tr>
  <tr>
    <td>SQLAutoIncrement</td>
    <td>Field</td>
    <td>N/A</td>
    <td>Declares a field as auto incrementing. For use in creating a table</td>
  </tr>
  <tr>
    <td>SQLDatabaseEngine</td>
    <td>Class</td>
    <td>String</td>
    <td>Sets the database engine. Default is InnoDB.</td>
  </tr>
  <tr>
    <td>SQLDefault</td>
    <td>Field</td>
    <td>Object</td>
    <td>Sets the default value for the SQL field.</td>
  </tr>
  <tr>
    <td>SQLIgnore</td>
    <td>Field</td>
    <td>N/A</td>
    <td>Sets the field to be ignored.</td>
  </tr>
  <tr>
    <td>SQLIndex</td>
    <td>Field</td>
    <td>N/A</td>
    <td>Sets the field to have a single field database index.</td>
  </tr>
  <tr>
    <td>SQLNull</td>
    <td>Field</td>
    <td>N/A</td>
    <td>Sets the field to default to a null value.</td>
  </tr>
  <tr>
    <td>SQLOmit</td>
    <td>Field</td>
    <td>N/A</td>
    <td>Sets the field to default to omitted when inserting. For use with auto-increment and default values.</td>
  </tr>
  <tr>
    <td>SQLPrimaryKey</td>
    <td>Field</td>
    <td>N/A</td>
    <td>Sets the field as a Primary Key. Required for use of Updating and Deleting.</td>
  </tr>
  <tr>
    <td>SQLPropertyName</td>
    <td>Field</td>
    <td>String</td>
    <td>Changes the field's SQL name from the class field name.</td>
  </tr>
  <tr>
    <td>SQLUnique</td>
    <td>Field</td>
    <td>N/A</td>
    <td>Sets the field's value as unique in the database table.</td>
  </tr>
</table>
