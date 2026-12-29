MCQ | ¿Cuáles son los cinco servicios de Azure DevOps? |
A | Boards, Repos, Pipelines, Artifacts and Test Plans |
O | Boards, Repos, Actions, Packages and Wiki |
O | Boards, Git, Jenkins, Artifacts and Monitor |
O | Repos, Pipelines, Key Vault, App Service and Test Plans |

MCQ | ¿Cuál es la jerarquía en Azure DevOps? |
A | Organization, then project, then repositories, pipelines and boards |
O | Project, then organization, then repositories |
O | Subscription, then resource group, then repository |
O | Repository, then project, then organization |

MCQ | Stage, job y step: ¿cómo se relacionan? |
A | Stages are phases, each job runs on one agent, steps run in order inside a job |
O | Jobs contain stages, and each step runs on its own agent |
O | Steps are phases, stages run on agents, jobs are commands |
O | Each stage runs on one agent and its jobs share the disk |

MCQ | ¿Qué es continuous deployment? |
A | Every green change is released automatically |
O | Every change is built and tested, nothing more |
O | Every change is ready to deploy, and a person decides when |
O | The team deploys on a fixed weekly schedule |

MCQ | ¿Por qué compilar una vez y pasar un artefacto entre stages? |
A | So the files that were tested are the ones deployed everywhere |
O | Because a pipeline can only run one build per day |
O | So each environment can compile with its own code |
O | To avoid needing tests in later stages |

MCQ | ¿Dónde viven los secretos de un pipeline? |
A | In secret variables or Azure Key Vault |
O | In the YAML file, encoded in base64 |
O | In a .env file committed to a private repository |
O | In the build artifact |

MCQ | ¿Cómo exiges que la build pase en las pull requests de Azure Repos? |
A | With a build validation branch policy |
O | With a `pr:` trigger in the YAML |
O | With a `trigger:` entry for the target branch |
O | With a required tag on the commit |

MCQ | ¿Cómo se revierte una release? |
A | Redeploy the previous artifact, with database changes kept backward compatible |
O | Run `git reset --hard` on the production server |
O | Delete the pipeline run that deployed it |
O | Rebuild the old commit by hand on each server |

MCQ | ¿Dónde se configuran las aprobaciones antes de desplegar en producción? |
A | On the environment that the deployment job targets |
O | On the repository settings |
O | In a variable group description |
O | In the agent pool |
