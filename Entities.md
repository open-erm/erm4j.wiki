# Entities

Entities are the main building blocks of ER model. Entity is a persistent object that can be saved and restored to\from relational DB.

## Fields
Entity object is described with the following fields
<table>
<thead>
  <tr>
    <th>Field</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
     <td>UID</td>
     <td>String</td>
     <td>Unique identifier of entity throughout all models</td>
  </tr>
  <tr>
     <td>System name</td>
     <td>String</td>
     <td>System name of the entity is a brief name used to address entity in code \ used for code generation.
         System name can have no whitespaces and usually is set in camel-case
    </td>
  </tr>
  <tr>
     <td>Name</td>
     <td>String</td>
     <td>Name of the entity is a human-readable logical (business) name .
         Name can include several words and is used in information model and business analysis
    </td>
  </tr>
  <tr>
     <td>Description</td>
     <td>String</td>
     <td>Short text describing entity from business point of view
    </td>
  </tr>

</tbody>
</table>

## Attributes
Each entity can have a number of attributes.
<table>
<thead>
  <tr>
    <th>Field</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
     <td>1</td>
     <td>2</td>
     <td>2</td>
  </tr>
</tbody>
</table>
