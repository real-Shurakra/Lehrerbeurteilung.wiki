<table>
  <tr>
    <th>Implementiert </th>
    <th>Bezeichnung</th>
    <th>Adminonly </th>
    <th>Funktion</th>
  </tr>
<tr>
	<td>✔</td>
	<td>Benutzer Login</td>
	<td>❌</td>
	<td>
		<details>
			<summary>loginUser()</summary>
			<ul>
				<li>
					Parameter:
					<ul>
						<li>mode = "loginUser"</li>
						<li>mail = <i>mail des Benutzers als string</li>
						<li>passwort = <i>Passwort des Benutzers als string</li>
					</ul>
				</li>
				<li>
					Return:
					<ul>
						<li>array('returncode'=>true, 'returnvalue'=>string)<br>Benutzer gefunden.</li>
						<li>array('returncode'=>true, 'returnvalue'=>false)<br>Benutzer nicht gefunden</li>
					</ul>
				</li>
				<li>
					Exception:
					<ul>
						<li>array('returncode'=>false, 'returnvalue'=>string)<br>'returnvalue' enthält Name der Log Datei</li>
					</ul>
				</li>
			<ul>
		</details>
	</td>
</tr>
<tr>
	<td>✔</td>
	<td>Neuen User anlegen</td>
	<td>✔</td>
	<td>
		<details>
			<summary>addUser()</summary>
			<ul>
				<li>
					Parameter:
					<ul>
						<li>mode = "addUser"</li>
						<li>mail = <i>mail des neuen Benutzers</i></li>
						<li>firstname = <i>Vorname des neuen Benutzers</i></li>
						<li>lastname = <i>Nachname des neuen Benutzers</i></li>
						<li>defaultPassword = <i>Das vom Admin vergebene Password</i></li>
					</ul>
				</li>
				<li>
					Return:
					<ul>
						<li>array('returncode'=>true,'returnvalue'=>true)<br>User angelegt</li>
						<li>array('returncode'=>true,'returnvalue'=>false)<br>User nicht angelegt. Password verkehrt?</li>
					</ul>
				</li>
				<li>
					Exception:
					<ul>
						<li>array('returncode'=>false, 'returnvalue'=>string)<br>'returnvalue' enthält Name der Log Datei</li>
					</ul>
				</li>
			<ul>
		</details>
	</td>
</tr>
<tr>
	<td>✔</td>
	<td>Passwort ändern</td>
	<td>❌</td>
	<td>
		<details>
			<summary>changePassword()</summary>
			<ul>
				<li>
					Parameter:
					<ul>
						<li>mode = "changePassword"</li>
						<li>oldPasswort = <i>Altes Benutzerpasswort</i></li>
						<li>newPasswort = <i>Neues Benutzerpasswort</i></li>
					</ul>
				</li>
				<li>
					Return:
					<ul>
						<li>array ('returncode'=>true,'returnvalue'=>boolean)<br>returnvalue true wenn geändert sonst false. Password verkehrt?</li>
					</ul>
				</li>
				<li>
					Exception:
					<ul>
						<li>array('returncode'=>false, 'returnvalue'=>string)<br>'returnvalue' enthält Name der Log Datei</li>
					</ul>
				</li>
			<ul>
		</details>
	</td>
</tr>
<tr>
	<td>✔</td>
	<td>Passwort resetten</td>
	<td>✔</td>
	<td>
		<details>
			<summary>resetPassword()</summary>
			<ul>
				<li>
					Parameter:
					<ul>
						<li>mode = "resetPassword"</li>
						<li>password= <i>Passwort des aktuellen Root Users</i></li>
						<li>resetUser= <i>Benutzername des rückzusetzenden Users</i></li>
						<li>stdPassword= <i>Neues Password für den User</i></li>
					</ul>
				</li>
				<li>
					Return:
					<ul>
						<li>array ('returncode'=>true,'returnvalue'=>true)<br>geändert</li>
						<li>
							array ('returncode'=>true,'returnvalue'=>integer)
							<ul>
								<li>3 - Passwort zu kurz. Min. 8 Zeichen</li>
								<li>4 - Passwort enthält Leerzeichen</li>
								<li>5 - Passwort enthält Semikolon</li>
							</ul>
						</li>
					</ul>
				</li>
				<li>
					Exception:
					<ul>
						<li>array('returncode'=>false, 'returnvalue'=>string)<br>'returnvalue' enthält Name der Log Datei</li>
					</ul>
				</li>
			<ul>
		</details>
	</td>
</tr>
<tr>
	<td>✔</td>
	<td>Login Zustand erfragen</td>
	<td>❌</td>
	<td>
		<details>
			<summary>checkLogin()</summary>
			<ul>
				<li>
					Parameter:
					<ul>
						<li>mode = "checkLogin"</li>
					</ul>
				</li>
				<li>
					Return:
					<ul>
						<li>
							array ('returncode'=>true,'returnvalue'=>boolean)
							<ul>
								<li>true - eingeloggt</li>
								<li>false - nicht eingeloggt</li>
							</ul>
						</li>
					</ul>
				</li>
				<li>
					Exception:
					<ul>
						<li>array('returncode'=>false, 'returnvalue'=>string)<br>'returnvalue' enthält Name der Log Datei</li>
					</ul>
				</li>
			<ul>
		</details>
	</td>
</tr>
<tr>
	<td>✔</td>
	<td>User löschen</td>
	<td>✔</td>
	<td>
		<details>
			<summary>deleteUser()</summary>
			<ul>
				<li>
					Parameter:
					<ul>
						<li>mode = "deleteUser"</li>
						<li>password= _Passwort des aktuellen Root Users_</li>
						<li>deleteThis= _Benutzername des zu löschenden Users_</li>
					</ul>
				</li>
				<li>
					Return:
					<ul>
						<li>array ('returncode'=>true,'returnvalue'=>true)<br>Benutzer gelöscht</li>
						<li>
							array ('returncode'=>true,'returnvalue'=>integer)
							<ul>
								<li>3 - Passwort zu kurz. Min. 8 Zeichen</li>
								<li>4 - Passwort enthält Leerzeichen</li>
								<li>5 - Passwort enthält Semikolon</li>
								<li>6 - Zu löschenden Benutzer nicht gefunden</li>
								<li>7 - Zu löschender Benutzer nach Löschung noch in Datenbank</li>
							</ul>
						</li>
					</ul>
				</li>
				<li>
					Exception:
					<ul>
						<li>array('returncode'=>false, 'returnvalue'=>string)<br>'returnvalue' enthält Name der Log Datei</li>
					</ul>
				</li>
			<ul>
		</details>
	</td>
</tr>
<tr>
	<td>✔</td>
	<td>Alle Benutzer auslesen</td>
	<td>✔</td>
	<td>
		<details>
			<summary>getAllUser()</summary>
			<ul>
				<li>
					Parameter:
					<ul>
						<li>mode = "getAllUser"</li>
					</ul>
				</li>
				<li>
					Return:
					<ul>
						<li>array ('rc'=>true,'rv'=>array)</li>
					                <ul>
                                                            <li>array(array(), array(), ... )</li>
					                        <ul>
                                                                    <li>mail - Benutzer Mail Adresse</li>
                                                                    <li>0 - Benutzer Mail Adresse</li>
                                                                    <li>isroot - 1 wenn Benutzer Root sonst 0</li>
                                                                    <li>1 - 1 wenn Benutzer Root sonst 0</li>
                                                                    <li>creationdate - Erstellzeitpunkt als Timestamp</li>
                                                                    <li>2 - Erstellzeitpunkt als Timestamp</li>
					                        </ul>
					                </ul>
						<li>array ('rc'=>true,'rv'=>false)</li>
					</ul>
				</li>
				<li>
					Exception:
					<ul>
						<li>array('returncode'=>false, 'returnvalue'=>string)<br>'returnvalue' enthält Name der Log Datei</li>
					</ul>
				</li>
			<ul>
		</details>
	</td>
</tr>
</table>