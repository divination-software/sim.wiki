## Flowchart One

![Flowchart One](https://lh3.googleusercontent.com/HmzW6d1Hgxmw4TBmieieYVlEjFxVPmvE2hKD682QUKohDPqOgYQU2zFaVZul_SNncoqMkVsl7iZIHJs=w1366-h702-rw)

ID | Object Description
--- | ---
0 | An edge with `source=2` and `target=3`
1 | An edge with `source=3` and `target=4`
2 | A Source
3 | An Action
4 | An Exit

### Representation

**Python**
```py
nodes = {'2': {}, '3': {}, '4': {}}

nodes['2']['type'] = 'Source'
nodes['2']['next'] = '3'
nodes['2']['node'] = # pointer to the Source instance

nodes['3']['type'] = 'Action'
nodes['3']['next'] = '4'
nodes['3']['node'] = # pointer to the Action instance

nodes['4']['type'] = 'Exit'
nodes['4']['next'] = None
nodes['4']['node'] = # pointer to the Exit instance
```

## Flowchart Two

![Flowchart Two](https://lh4.googleusercontent.com/ABXLFCVsqv_BEKYtL7gjIepSYx3Z5uoqaQhrLRqfio2frT72J2sSDp5VN0_PbRoFGn0iU8WZVB_4kKE=w1366-h702-rw)

ID | Object Description
--- | ---
0 | An edge with `source=4` and `target=5`
1 | An edge with `source=5` and `target=7`
2 | An edge with `source=5` and `target=6`
3 | An edge with `source=6` and `target=7`
4 | A Source
5 | An Decision
6 | An Action
7 | An Exit

### Representation

**Python**
```py
nodes = {'4': {}, '5': {}, '6': {}, '7': {}}

nodes['4']['type'] = 'Source'
nodes['4']['next'] = '5'
nodes['4']['node'] = # pointer to the Source instance

nodes['5']['type'] = 'Decision'
nodes['5']['next'] = {'1': '7', '2': '6'}
nodes['5']['node'] = # pointer to the Decision instance

nodes['6']['type'] = 'Action'
nodes['6']['next'] = '7'
nodes['6']['node'] = # pointer to the Action instance

nodes['7']['type'] = 'Exit'
nodes['7']['next'] = None
nodes['7']['node'] = # pointer to the Exit instance
```
