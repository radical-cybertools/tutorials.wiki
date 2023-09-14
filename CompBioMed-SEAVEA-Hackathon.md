* 15 September 2023
* [Official website](https://www.compbiomed-conference.org/compbiomed-seavea-hackathon/)
* [Intro and Agenda](https://app1.edoobox.com/en/LRZ/Onsite%20Courses/Course.ed.df2b79ccd7e3_7962668848.CompBioMed%20-%20SEAVEA%20Hackathon)

# RADICAL Cybertools (RCT) Tutorials and Exercises

In preparation to the hackathon, participants can review the RCT tutorials and exercises by launching a Docker container on their laptops/workstation.

```bash
wget https://raw.githubusercontent.com/radical-cybertools/tutorials/main/docker/docker-compose.yaml
export RCT_TUTORIAL_TAG=seavea-hackathon
docker compose up -d
docker compose logs -f rct-tutorials
```

This will launch two containers and return a JupyterLab local URI. Open that URI with your browser. There, you will find two getting started tutorials with related exercises.

