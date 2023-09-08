**Welcome to the RADICAL-Cybertools Tutorial!**

[RADICAL-Cybertools](http://radical-cybertools.github.com/) provide interoperable access to compute and data resources, support task-level parallelism and support “custom workflows” that are very common and prevalent in usage. There are three tutorials: the first is on RADICAL-Pilot, the second on RepEx and the third on EnMD-Toolkit.

In turn, each RADICAL-Cybertools tutorial will have three parts:

1. The first is the ability to work through previously created and existing user guide so as to develop a basic understanding of the tools and how these tools can help Molecular Science problems,
2. The second will be to use specific examples created for the purpose of the workshop; these will be based upon the user guide but will require the participants to “scale” onto real supercomputers,
3. Open ended exercises that will allow the participants to apply the tools and techniques learnt to their own scientific problems.

The first part of each workshop will be performed on laptop/local resources. However, in order to appreciate the power of the tools, the second and third part will be performed on systems that are capable of supporting multiple simulations concurrently.

Here is the [schedule](https://docs.google.com/document/d/1uk-iorvycdbzi4dZooSfKkV_a4tcD4QvtOWMOKfqRxg/edit) for Workshop 5.

Here is a [link to a pre-workshop survey](https://docs.google.com/forms/d/1bCu9NwFabSwt6Nvje6JWTSeEjp7DtErUqhvnkx_6Bb8/viewform)

Here is a [link to a post-workshop survey](https://docs.google.com/a/santcroos.net/forms/d/1ZymVxwHnqD5gY2uqCLeHmnW-klnZ83M10RmSyYJepa8/viewform)

Please find workshop [summary report](https://github.com/radical-cybertools/tutorials/blob/master/CECAM/CECAMworkshopreport.pdf) and [lessons learnt](https://goo.gl/CkVFro)

## Part I: Introduction to RADICAL-Cybertools

Slides Lecture Slides

## Part II [RADICAL-Pilot](http://github.com/radical-cybertools/radical.pilot)

* A brief overview of [RADICAL-Pilot](https://web.archive.org/web/20200910040355/http://radicalpilot.readthedocs.org/)
  * Introduction
  * User Guide
* [Exercises](https://github.com/radical-cybertools/tutorials/wiki/CECAM-2015---RP--Exercises) using RADICAL-Pilot
* Open Exercises using RADICAL-Pilot

## Part III [RepEx Framework](http://github.com/radical-cybertools/RepEx)

* A brief overview of the [RepEx-Framework](http://repex.readthedocs.org/en/master/)
* [Exercises](https://github.com/radical-cybertools/tutorials/wiki/CECAM-2015-RepEx-Exercises) using RepEx
* Open Exercises using RepEx

## Part IV [Ensemble MD Framework](http://github.com/radical-cybertools/radical.ensemblemd)

* A brief overview of the [EnMD-Framework](http://radicalensemblemd.readthedocs.org/en/latest/)
* [Exercises](https://github.com/radical-cybertools/tutorials/wiki/CECAM-2015-EnsembleMD-Exercises) using EnMD
* Open Exercises using EnMD

## Using the XSEDE endpoint

We will use workflow.iu.xsede.org as access point to the XSEDE supercomputers (Stampede and Comet). The exercises will guide you in detail through the installation and configuration of RADICAL-Pilot -- but the quick procedure is:

* login to workflow.iu.xsede.org, use you XSEDE Portal account username/password
* run the following commands

```
source /opt/tutorials/radical-tutorial/rp-tut.sh
virtualenv --system-site-packages $HOME/ve
source $HOME/ve/bin/activate
pip install radical.pilot
radicalpilot-version
cd $HOME/ve/share/radical.pilot/examples/
```

## Relevant URLs

The following URLs correspond to the main project websites. It may be helpful to visit these websites after the tutorial is over, for your reference.

* RADICAL-EnMD : [http://github.com/radical-cybertools/radical.ensemblemd](http://github.com/radical-cybertools/radical.ensemblemd)
* RADICAL-RepEx: [https://github.com/radical-cybertools/radical.repex](https://github.com/radical-cybertools/radical.repex)
* RADICAL-Pilot: [http://github.com/radical-cybertools/radical.pilot](http://github.com/radical-cybertools/radical.pilot)
* RADICAL-SAGA : [http://github.com/radical-cybertools/saga-python](http://github.com/radical-cybertools/saga-python)
* RADICAL-UTILS: [http://github.com/radical-cybertools/radical.utils](http://github.com/radical-cybertools/radical.utils)
* ExTASY : [http://github.com/radical-cybertools/ExTASY](http://github.com/radical-cybertools/ExTASY)