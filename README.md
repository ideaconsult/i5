i5
==

IUCLID5 and IUCLID6 support

JAXB generated classes from [IUCLID5.4 , IUCLI5.5 ,IUCLID5.6 and IUCLID6 XSD schema](http://iuclid.eu/index.php?fuseaction=home.format&type=public) 

Available at [Maven repository](https://nexus.ideaconsult.net/#nexus-search;quick~i5z)

Parses IUCLID 5.4 / IUCLID 5.5 / IUCLID 5.6 / IUCLID 6 files into internal [AMBIT](http://ambit.sf.net) data model. 
Enables import of IUCLID 5 & IUCLID6 files into AMBIT database.

Stable release
````
<dependency>
  <groupId>net.idea</groupId>
  <artifactId>i5z</artifactId>
  <version>2.0.0</version>
</dependency>
````

Development snapshot
````
<dependency>
  <groupId>net.idea</groupId>
  <artifactId>i5z</artifactId>
  <version>2.2.0-SNAPSHOT</version>
</dependency>
````


### Acknowledgements

* [CEFIC LRI EEM9.3-IC inking LRI AMBIT Chemoinformatic system with the IUCLID Substance database to Support Read-across of Substance endpoint data and Category formation](http://cefic-lri.org/projects/eem9-3-ic-linking-lri-ambit-chemoinformatic-system-with-the-iuclid-substance-database-to-support-read-across-of-substance-endpoint-data-and-category-formation)
* [eNanoMapper FP7 #604134](http://www.enanomapper.net) (implementation of the code for parsing OHT templates 101-113 for nanomaterial physicochemical characterisation)

## CI and snapshots

Pull requests run Maven verification without Nexus credentials. After an upstream
snapshot changes, use **Actions → Maven CI → Run workflow** on the desired branch
to rebuild against Nexus. Leave **Publish snapshots** unchecked for verification.

The `master` branch builds `2.2.0-SNAPSHOT` against AMBIT `4.1.0-SNAPSHOT`.

Use JDK 8. CI compiles tests and packages test JARs without executing the tests.

```sh
mvn -U clean verify -DskipTests=true
```

### Publishing

An administrator must first restrict the `nexus-snapshots` environment to the
branches above and set its `NEXUS_USERNAME` and `NEXUS_PASSWORD` secrets for
snapshot uploads only. The repository variable `NEXUS_PUBLISH` controls publication.

- Unset or `disabled` permits verification only.
- `manual` enables publication through **Run workflow** with **Publish snapshots** checked.
- `automatic` also publishes successful pushes to `master`.

Publication rebuilds the verified commit on a fresh runner and skips test execution
while retaining test JARs. It rejects superseded revisions. Maven uploads can fail
partway through, so inspect Nexus before retrying. Keep only one CI publisher
active for each snapshot version.
