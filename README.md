# GreekDraCor
46 ancient Greek plays in [TEI P5](https://tei-c.org/guidelines/p5/) format. 45 plays adapted from the [Perseus Digital Library](https://github.com/PerseusDL), first converted to DraCor format in May 2019, rebooted in 2026. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Menander’s comedy “Dyskolos” derived from Wikisource, licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).

The corpus is maintained by Julia Jennifer Beine (University of Würzburg) and Frank Fischer (Freie Universität Berlin).

Content: 7 plays by Aeschylus, 8 by Sophocles, 19 by Euripides, 11 by Aristophanes, 1 by Menander.

## Reboot
**This corpus has been completely rebooted in 2026.** 

### Enhancements
The rebooted GreekDraCor is based on the latest version of the files from the [Perseus Digital Library](https://github.com/PerseusDL) (PDL) and includes a transformation pipeline from the PDL GitHub repository to the GreekDraCor GitHub repository. During the transformation, the PDL files are particularly enriched with information on the dramatic characters (sex, role, relations, Wikidata ID). Moreover, we have employed a new method to generate the co-occurrence network data from the TEI markup for GreekDraCor. We now provide more precise network data of the co-occurrences of speaking characters (see [here](https://github.com/dracor-org/greekdracor/wiki/Notes-on-the-Segmentation-of-the-Greek-Plays)). Finally, the rebooted GreekDraCor now includes the 6 plays by Euripides that were missing from the old GreekDraCor. We revised the files starting from 25 April 2026 and merged the rebooted files on 25 August 2026 (see [here](https://github.com/dracor-org/greekdracor/pull/49)). 

###  Further Remarks
The GreekDraCor version from June 2020 to July 2026 provided automatic metrical markup by Dmitry S. Krylov. That metrical markup may be accessed via the git commit history. Note that the automatic metrical markup method has been developed with a focus on the iambic trimeter in tragedy and included quite a few undefined syllables. Thus, it might need further revision for scholarly use. More information on the metrical markup may be found in the related bachelor’s thesis:  
Dmitry S. Krylov: Цифровые подходы к ямбическому триметру в древнегреческой трагедии [Digital Approach to Iambic Trimeter in Ancient Greek Tragedy]. HSE University Moscow 2020. [Link](https://www.hse.ru/edu/vkr/369849386).

## Scans of the editions on which the Perseus Digital Library team based their digitisation

* Aeschylus. With an English translation by Herbert Weir Smyth. In two volumes. 
  * [Volume I. London: William Heinemann; New York: G. P. Putnam’s Sons 1922. (= The Loeb Classical Library 145).](https://archive.org/details/L145AeschylusISuppliantPersiansPrometheusSevenAgainstThebes/page/n2/)
    * Suppliant Maidens. Persians. Prometheus. Seven Against Thebes.
  * [Volume II. London: William Heinemann; New York: G. P. Putnam’s Sons 1926. (= The Loeb Classical Library 146).](https://archive.org/details/aeschyluswitheng02aescuoft/page/n8/)
    * Agamemnon. Libation-Bearers. Eumenides. <s>Fragments.</s>

* Sophocles. With an English translation by F. Storr. In two volumes. 
  * [Volume I. London: William Heinemann; New York: The Macmillan Co. 1912 (= The Loeb Classical Library 20).](https://archive.org/details/sophoclesstor01sophuoft/page/n8/)
    * Oedipus the King. Oedipus at Colonus. Antigone.
  * [Volume II. London: William Heinemann; New York: The Macmillan Co. 1913 (= The Loeb Classical Library 21).](https://archive.org/details/sophoclesstor02sophuoft/page/n8/)
    * Ajax. Electra. Trachiniae. Philoctetes.

* [The Oxyrhynchus Papyri. Part IX. Edited with Translations and Notes by Arthur S. Hunt. London: Egypt Exploration Fund 1912. Number 1174. pp. 30–86.](https://archive.org/details/pt9oxyrhynchuspa00grenuoft/page/30/)
  * Ichneutae.

* Euripidis Fabulae. Recognovit brevique adnotatione critica instruxit Gilbertus Murray.
  * [Tomus I. Oxford: Clarendon Press 1902 (= Scriptorum Classicorum Bibliotheca Oxoniensis).](https://archive.org/details/euripidisfabulae01euriuoft/page/n8/)
    * Cyclops. Alcestis. Medea. Heraclidae. Hippolytus. Andromacha. Hecuba.
  * [Tomus II. 3rd edition. Oxford: Clarendon Press 1913 (= Scriptorum Classicorum Bibliotheca Oxoniensis).](https://archive.org/details/euripidisfabu02euri/page/1/)
    * Supplices. Hercules. Ion. Troiades. Electra. Iphigenia Taurica.
  * [Tomus III. 2nd edition. Oxford: Clarendon Press 1913 (= Scriptorum Classicorum Bibliotheca Oxoniensis).](https://archive.org/details/euripidisfabulae03euri_0/page/n6/)
    * Helena. Phoenissae. Orestes. Bacchae. Iphigenia Aulidensis. Rhesus.

* Aristophanis Comoediae. Recognoverunt brevique adnotatione critica instruxerunt F. W. Hall et W. M. Geldart. 2 Tomi. 
  * [Tomus I. 2nd edition. Oxford: Clarendon Press 1906 (= Scriptorum Classicorum Bibliotheca Oxoniensis).](https://archive.org/details/aristophaniscomo01arisuoft/page/n8/)
    * Acharnenses. Equites. Nubes. Vespae. Pax. Aves.
  * [Tomus II. 2nd edition. Oxford: Clarendon Press [1907] (= Scriptorum Classicorum Bibliotheca Oxoniensis).](https://archive.org/details/aristophaniscomo02arisuoft/page/n8)
    * Lysistrata. Thesmophoriazusae. Ranae. Ecclesiazusae. Plutus. <s>Fragmenta.</s>

## Releasing

Releases are prepared by the [Release](.github/workflows/release.yml)
workflow using the
[DraCor release action](https://github.com/dracor-org/dracor-release-action).
Run it from the Actions tab (**Actions → Release → Run workflow**). It
validates the TEI files, determines the version, checks
[corpus.xml](corpus.xml), [CITATION.cff](CITATION.cff) and
[.zenodo.json](.zenodo.json) for consistency, sets the version and release
date in CITATION.cff and .zenodo.json, commits to `main` and creates a draft
release. The job summary explains how to complete the release. Run it with
*dry-run* first to see what would happen. Validation is skipped if the same
TEI files have already been validated by an earlier release run or a manual
run of the Validate TEI documents workflow.

Versions follow [SemVer](https://semver.org) without a `v` prefix. By default
each release increments the minor version (1.1.0, 1.2.0, …). Choose a *bump*
or enter a *version* to override this. A manual version must directly follow
the latest release.

The first release is done in two steps, so that the concept DOI from Zenodo
can be included in the first stable release:

1. Switch on the repository in the
   [Zenodo GitHub settings](https://zenodo.org/account/settings/github/).
2. Run the workflow. It prepares the release candidate `1.0.0-rc.1`. Publish
   the draft release.
3. Copy the concept DOI from the Zenodo record ("Cite all versions").
4. Run the workflow again with that DOI as *concept-doi*. It adds the DOI to
   corpus.xml and CITATION.cff and prepares `1.0.0`. Publish the draft
   release.

Zenodo takes the metadata of the archived release from .zenodo.json, which
takes precedence over CITATION.cff, so changes to the metadata (authors,
description, keywords) need to be made in both files.

Releases are made by committing to `main` with the workflow token, so `main`
must not be protected against pushes from GitHub Actions.

## Generate from Perseus Files

```sh
./perseus2dracor.sh
```
