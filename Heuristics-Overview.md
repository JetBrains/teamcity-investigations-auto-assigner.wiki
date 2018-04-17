The plugin will apply the heuristics in the following order:

| Order | Name                         | Description of Heuristic                                                                                                                                               |
|-------|------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1     | Only One Committer Heuristic | Assign an investigation to a user if the user is the only committer.                                                                                           
| 2     | Detect Broken File Heuristic | Assign an investigation to a user if the user is the only committer who changed the suspicious file. The suspicious file is the one which probably caused this failure. |
| 3     | Default User Heuristic       | Assign an investigation to the default responsible user.                                                                                                                 |
| ...   | ...                          | ...                                                                                                                                                                    |