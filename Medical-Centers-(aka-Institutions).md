A `Medical Center` represents a place like a medical center or an institution. Related data are managed both by the `biobank` (as Sources) and by the `clinicalManager` module (as Institutions) with some annoying overlaps.

Related tables in MySQL are:
* biobank: `biobanca.source`
* clinicalManager: `clinical.coreInstitution_institution;`

In the neo4j graph, Medical Center nodes are labelled as `Institution`. If you want to get them, try the Cypher query below: 

    MATCH (n:Institution) RETURN n

## How to create a new Medical Center
For creating a medical center you need 2 pieces of information:
* the name (e.g., _Addenbrookes_)
* the internal name (a kind of id. We usually use a 2-characters-long string e.g., _AA_)

In order to create **all required data**, run `createMedicalCenter.sh`. Here is an example.

Run the script
```
$ bash createMedicalCenter.sh 
```

You will be prompted for medical center `name`. In this example we are going to type: **_The Hospital_**

```
Hello there, you are going to create a new Medical Center...

Enter the name of the medical center (e.g., Addenbrookes) and press [ENTER]: 
The Hospital
```
Then, you will be prompted for medical center `internal name`. In this example we are going to type: **_ZZ_**
```
Enter the 2-characters internal name of the medical center  (e.g., AB) and press [ENTER]: 
ZZ
```
A final output message, similar to the one below, should confirm that all worked fine.
```
Medical Center created in biobank
	name: The Hospital
	type: Hospital
	internalName: ZZ

/srv/www/clinicalManager/corePatient/models.py:7: RemovedInDjango18Warning: `WgObjectManager.get_query_set` method should be renamed `get_queryset`.
  class WgObjectManager(models.Manager):
             
Medical Center created in clinicalManager
	name: The Hospital
	institutionType: Medical Center
	identifier: ZZ
```

Please, ignore the warning message. It's due to a deprecation of a method.

Great! You are done!!

### How to check if everything is fine
In MySQL
```

mysql> select * from biobanca.source where internalName = 'ZZ';
+-----+--------------+----------+--------------+
| id  | name         | type     | internalName |
+-----+--------------+----------+--------------+
| 147 | The Hospital | Hospital | ZZ           |
+-----+--------------+----------+--------------+
1 row in set (0.00 sec)
mysql> select * from clinical.coreInstitution_institution where identifier = 'ZZ';
+----+------------+--------------+-----------------+
| id | identifier | name         | institutionType |
+----+------------+--------------+-----------------+
| 85 | ZZ         | The Hospital | Medical Center  |
+----+------------+--------------+-----------------+
1 row in set (0.00 sec)
```

In neo4j

```
MATCH (n:Institution {identifier :'ZZ'}) RETURN n
```
You should get your brand new medical center.


## How to link a Medical Center to a Project
See the Project page.
