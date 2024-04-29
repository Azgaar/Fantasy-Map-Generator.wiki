In this document I would like to outline the expected data structure. 

Relevant links:
* [Current data model](https://github.com/Azgaar/Fantasy-Map-Generator/wiki/Data-model)
* [Trello ticket](https://trello.com/c/IWltiMC2/902-rework-save-data-format)
* [Refactor branch contract changes](https://github.com/Azgaar/Fantasy-Map-Generator/pull/842)

Structure:
```yaml
{
  "meta": {
    "seed": "342342342323",
    "generatedAt": "2023-09-11T23:36:17.227Z",
    "savedAt": "2023-09-11T23:42:31.748Z",
    "revision": 2,
    "version": {
      "initial": "1.91.12",
      "current": "1.93.03"
    },
    "userAgent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.0.0 Safari/537.36",
    "copyright": "Azgaar's Fantasy Map Generator",
    "license": "MIT",
    "source": "http://azgaar.github.io/Fantasy-Map-Generator"
  },
  "settings": {
    "graph": {
      "width": 1280,
      "heigh": 740,
      "points": 50000
    },
    "heightmap": {
      "template": "Volcano",
      "isRandom": false,
      "isPrecreated": false,
      "isCustom": false
    },
    "cultures": {
      "set": "Oriental",
      "limit": 11,
      "sizeVariety": 2,
      "growthRate": 1.3
    },
    "states": {
      "limit": 14,
      "sizeVariety": 2,
      "growthRate": 3,
      "labels": {
        "mode": "auto"
      }
    },
    "provinces": {
      "ratio": 30
    },
    "burgs": {
      "limit": null,
      "showMfcgMap": true
    },
    "religions": {
      "limit": 7
    },
    "labels": {
      "autoHide": true,
      "rescaleOnZoom": true
    },
    "notes": {
      "pinned": false
    },
    "scaleBar": {
      "label": "",
      "position": {
        "x": 99,
        "y": 99
      }
    },
    "layers": {
      "heightmap": false,
      "states": true
    }
  },
  "style": {
    "scaleBar": {
      "size": 2,
      "backOpacity": 0.2,
      "backColor": "#ffffff",
    }
  },
  "world": {
    "name": "Narnia",
    "calendar": {
      "year": 2024,
      "era": "Test Era",
      "eraShort": "TE"
    },
    "climate": {
      "temperature": {
        "equator": 30,
        "northPole": -30,
        "southPole": -25
      },
      "winds": [225,45,225,315,135,315],
      "precipitation": 100
    },
    "geography": {
      "mapSize": 11,
      "latitudeShift": 50,
      "coordinates": {
        "latN": 34
      }
    },
    "measurements": {
      "distance": {
        "unit": "m",
        "scale": 3
      },
      "area": {
        "unit": "square",
        "scale": 1
      },
      "height": {
        "unit": "ft",
        "exponent": 2
      },
      "temperature": {
        "unit": "°C",
        "scale": 1
      },
      "population": {
        "scale": 1000,
        "urbanization": {
          "rate": 1,
          "density": 10
        }
      }
    },
    "rulers": {
      "0": {
        "i": 0,
        "type": "ruler",
        "points": [[0,0],[642,17]],
      }
    },
    "military": {
      "units": {
        "0": {
          "name": "infantry"
        }
      }
    },
    "biomes": {
      "0": {
        "name": "Marine",
        "isCustom": false
      }
    },
    "states": {
      "0": {},
      "1": {}
    },
    "notes": {
      "0": {}
    }
  },
  "grid": {
    "cells": {
      "i": [],
      "temp": []
    },
    "vertices": {
      "c": [[]]
    }
  },
  "pack": {
    "cells": {
      "i": [],
      "g": [],
      "states": []
    },
    "vertices": {
      "c": [[]]
    }
  }
}
```