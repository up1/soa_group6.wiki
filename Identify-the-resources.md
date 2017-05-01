# Authentication Service
<table>
<thead>
<tr>
  <th>Resource</th>
  <th>HTTP Method</th>
  <th>Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td>/auth</td>
  <td>GET</td>
  <td>Get token</td>
</tr>
<tr>
  <td>/auth?token={token}</td>
  <td>GET</td>
  <td>Get token data</td>
</tr>
<tr>
  <td>/auth/refreshtoken</td>
  <td>GET</td>
  <td>Refresh a token to the new one</td>
</tr>
</tbody>
</table>

***

# Document Service

<table>
<thead>
<tr>
    <th>Resource</th>
    <th>HTTP Method</th>
    <th>Description</th>
</tr>
</thead>
<tbody>
<tr>
    <td>/documents/all/:keys?userID={id}&?order={order}&?orderBy={orderBy}</td>
    <td>GET</td>
    <td>Get all documents</td>
</tr>
<tr>
    <td>/documents</td>
    <td>POST</td>
    <td>Create a document</td>
</tr>
<tr>
    <td>/documents/{id}</td>
    <td>GET</td>
    <td>Get a document</td>
</tr>
<tr>
    <td>/documents/{id}</td>
    <td>PUT</th>
    <td>Update a document</td>
</tr>
<tr>
    <td>/documents/{id}</td>
    <td>DELETE</td>
    <td>Delete a document</td>
</tr>
<tr>
    <td>/documents/departments/{id}</td>
    <td>GET</th>
    <td>Get documents from a department</td>
</tr>
<tr>
    <td>/OwnerDepartment/{id}</td>
    <td>GET</td>
    <td>Get Owner Department By DocumentId</td>
</tr>
</tbody>
</table>

***
# Share Service
<table>
<thead>
<tr>
    <th>Resource</th>
    <th>HTTP Method</th>
    <th>Description</th>
</tr>
</thead>
<tbody>
<tr>
    <td>/documents/{id}/shares</td>
    <td>GET</td>
    <td>Get sharing statuses from a document</td>
</tr>
<tr>
    <td>/documents/{id}/shares</td>
    <td>POST</td>
    <td>Share a document</td>
</tr>
<tr>
    <td>/documents/{id}/shares</td>
    <td>DELETE</td>
    <td>Revoke sharing from a document</td>
</tr>
<tr>
    <td>/documents/{id}/shares/all</td>
    <td>DELETE</td>
    <td>Revoke all sharing from a document</td>
</tr>
</tbody>
</table>

***
# Department Service
<table>
<thead>
<tr>
    <th>Resource</th>
    <th>HTTP Method</th>
    <th>Description</th>
</tr>
</thead>
<tbody>
<tr>
    <td>/departments</td>
    <td>GET</td>
    <td>Get all departments</td>
</tr>
<tr>
    <td>/departments/{id}</td>
    <td>GET</td>
    <td>Get a department</td>
</tr>
</tbody>
</table>



