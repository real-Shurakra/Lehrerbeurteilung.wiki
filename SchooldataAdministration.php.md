<table>
    <tr>
        <th>Beschreibung</th>
        <th>Funktion</th>
    </tr>

    <tr>
        <td>Ein neues Fach anlegen</td>
        <td>
            <details>
                <summary>addClass()</summary>
                <ul>
                    <li>
                        Parameter:
                        <ul>
                            <li>className = <i>Name der neuen Klasse</i></li>
                            <li>studentCount = <i>Anzahl der Schüler in der Klasse</i></li>
                        </ul>
                    </li>
                    <li>
                        Return:
                        <ul>
                            <li>array('rc'=>true, 'rv'=>integer)
                                <ul>
                                    <li>0 - Klasse angelegt</li>
                                    <li>1 - Klasse bereits vorhanden</li>
                                    <li>2 - Klasse konnte nicht angelegt werden</li>
                                </ul>
                            </li>
                        </ul>
                    </li>
                    <li>
                        Exception:
                        <ul>
                            <li>array('rc'=>false, 'rv'=>string)<br>Beschreibung, wo der Fehler aufgetreten ist</li>
                        </ul>
                    </li>
                <ul>
            </details>
        </td>
    </tr>
    <tr>
        <td>Gebe die Namen aller Klassen wieder</td>
        <td>
            <details>
                <summary>getAllClasses</summary>
                <ul>
                    <li>
                        Return:
                        <ul>
                            <li>array('rc'=>true, 'rv'=>array(0,1,n))<br></li>
                        </ul>
                    </li>
                    <li>
                        Exception:
                        <ul>
                            <li>array('rc'=>false, 'rv'=>string)<br>Beschreibung, wo der Fehler aufgetreten ist</li>
                        </ul>
                    </li>
                <ul>
            </details>
        </td>
    </tr>
    <tr>
        <td>Gebe die Namen aller gelöschten Klassen wieder</td>
        <td>
            <details>
                <summary>getAllDeletedClasses</summary>
                <ul>
                    <li>
                        Return:
                        <ul>
                            <li>array('rc'=>true, 'rv'=>array(0,1,n))<br></li>
                        </ul>
                    </li>
                    <li>
                        Exception:
                        <ul>
                            <li>array('rc'=>false, 'rv'=>string)<br>Beschreibung, wo der Fehler aufgetreten ist</li>
                        </ul>
                    </li>
                <ul>
            </details>
        </td>
    </tr>
    <tr>
        <td>Gebe die Namen aller nicht gelöschten Klassen wieder</td>
        <td>
            <details>
                <summary>getAllNotDeletedClasses()</summary>
                <ul>
                    <li>
                        Return:
                        <ul>
                            <li>array('rc'=>true, 'rv'=>array(0,1,n))<br></li>
                        </ul>
                    </li>
                    <li>
                        Exception:
                        <ul>
                            <li>array('rc'=>false, 'rv'=>string)<br>Beschreibung, wo der Fehler aufgetreten ist</li>
                        </ul>
                    </li>
                <ul>
            </details>
        </td>
    </tr>
    <tr>
        <td>Wechsel des SoftDelete Flags der Klasse</td>
        <td>
            <details>
                <summary>switchSoftDeleteClasses()</summary>
                <ul>
                    <li>
                        Parameter:
                        <ul>
                            <li>className = <i>Name der Klasse</i></li>
                        </ul>
                    </li>
                    <li>
                        Return:
                        <ul>
                            <li>array('rc'=>true, 'rv'=>true)<br></li>
                        </ul>
                    </li>
                    <li>
                        Exception:
                        <ul>
                            <li>array('rc'=>false, 'rv'=>string)<br>Beschreibung, wo der Fehler aufgetreten ist</li>
                        </ul>
                    </li>
                <ul>
            </details>
        </td>
    </tr>
    <tr>
        <td>Eine Klasse umbennenen</td>
        <td>
            <details>
                <summary>renameClass()</summary>
                <ul>
                    <li>
                        Parameter:
                        <ul>
                            <li>oldClassName = <i></i></li>
                            <li>newClassName = <i></i></li>
                        </ul>
                    </li>
                    <li>
                        Return:
                        <ul>
                            <li>array('rc'=>true, 'rv'=>)<br></li>
                        </ul>
                    </li>
                    <li>
                        Exception:
                        <ul>
                            <li>array('rc'=>false, 'rv'=>string)<br>Beschreibung, wo der Fehler aufgetreten ist</li>
                        </ul>
                    </li>
                <ul>
            </details>
        </td>
    </tr>


