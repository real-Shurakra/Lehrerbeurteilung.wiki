<table>
  <tr>
    <th>Implementiert </th>
    <th>Bezeichnung</th>
    <th>Adminonly </th>
    <th>Funktion</th>
  </tr>
<tr>
	<td>✔</td>
	<td>Fach anlegen</td>
	<td>✔</td>
	<td>
		<details>
			<summary>addSubject()</summary>
			<ul>
				<li>
					Parameter:
					<ul>
						<li>mode = "addSubject"</li>
						<li>subjectName = <i>Name des neuen Fachs</i></li>
					</ul>
				</li>
				<li>
					Return:
					<ul>
						<li>array('returncode'=>true, 'returnvalue'=>true)<br>Fach angelegt</li>
						<li>array('returncode'=>true, 'returnvalue'=>false)<br>User ist nicht root</li>
					</ul>
				</li>
				<li>
					Exception:
					<ul>
						<li>array('returncode'=>false, 'returnvalue'=>$error->getMessage())<br>Gibt den Fehler direckt aus</li>
					</ul>
				</li>
			<ul>
		</details>
	</td>
</tr>
<tr>
	<td>✔</td>
	<td>Fach soft-delete umschalten</td>
	<td>✔</td>
	<td>
		<details>
			<summary>changeSubjectDelete()</summary>
			<ul>
				<li>
					Parameter:
					<ul>
						<li>mode = "changeSubjectDelete"</li>
						<li>subjectName = <i>Name des Fachs</i></li>
					</ul>
				</li>
				<li>
					Return:
					<ul>
						<li>array('returncode'=>true, 'returnvalue'=>true)<br>Fach angelegt</li>
						<li>array('returncode'=>true, 'returnvalue'=>false)<br>User ist nicht root</li>
					</ul>
				</li>
				<li>
					Exception:
					<ul>
						<li>array('returncode'=>false, 'returnvalue'=>$error->getMessage())<br>Gibt den Fehler direckt aus</li>
					</ul>
				</li>
			<ul>
		</details>
	</td>
</tr>
<tr>
	<td>✔</td>
	<td>Klasse anlegen</td>
	<td>✔</td>
	<td>
		<details>
			<summary>addClass()</summary>
			<ul>
				<li>
					Parameter:
					<ul>
						<li>mode = "addClass"</li>
						<li>className = <i>Name der Klasse</i></li>
						<li>studentCount = <i>Schüleranzahl</i></li>
					</ul>
				</li>
				<li>
					Return:
					<ul>
						<li>array('returncode'=>true, 'returnvalue'=>true)<br>Fach angelegt</li>
						<li>array('returncode'=>true, 'returnvalue'=>false)<br>User ist nicht root</li>
					</ul>
				</li>
				<li>
					Exception:
					<ul>
						<li>array('returncode'=>false, 'returnvalue'=>$error->getMessage())<br>Gibt den Fehler direckt aus</li>
					</ul>
				</li>
			<ul>
		</details>
	</td>
</tr>
<tr>
	<td>✔</td>
	<td>Klasse soft-delete</td>
	<td>✔</td>
	<td>
		<details>
			<summary>changeClassDelete()</summary>
			<ul>
				<li>
					Parameter:
					<ul>
						<li>mode = "changeClassDelete"</li>
						<li>className = <i>Name der Klasse</i></li>
					</ul>
				</li>
				<li>
					Return:
					<ul>
						<li>array('returncode'=>true, 'returnvalue'=>true)<br>Fach angelegt</li>
						<li>array('returncode'=>true, 'returnvalue'=>false)<br>User ist nicht root</li>
					</ul>
				</li>
				<li>
					Exception:
					<ul>
						<li>array('returncode'=>false, 'returnvalue'=>$error->getMessage())<br>Gibt den Fehler direckt aus</li>
					</ul>
				</li>
			<ul>
		</details>
	</td>
</tr>
</table>