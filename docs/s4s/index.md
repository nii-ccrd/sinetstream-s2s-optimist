# optimist S4S

取得時刻とDevice UUIDを保持して送信します。以下にProfileごとのMQTTトピックと固定入力を示します。

## optimist/camera-segment/v1

`s4s/v1/optimist/camera-segment/v1/a7449b5e-92ed-4d94-97b4-5e45b7be132a/cam1/event`

```json
[
  {
    "bt": 1796259600,
    "n": "meta/boot_id",
    "vs": "11e1ca32-cab9-4000-ba09-101030201015"
  },
  {
    "n": "meta/seq",
    "u": "count",
    "v": 0
  },
  {
    "n": "event/name",
    "vs": "segment_uploaded"
  },
  {
    "n": "media/id",
    "vs": "11e1ca32-cab9-4000-ba09-101030201015"
  },
  {
    "n": "media/duration",
    "u": "s",
    "v": 2
  },
  {
    "n": "segment/upload",
    "vs": "01e1ca32-cab9-4000-ba09-101030201015"
  },
  {
    "n": "segment/bytes",
    "u": "B",
    "v": 100000
  },
  {
    "n": "segment/frames",
    "u": "count",
    "v": 50
  },
  {
    "n": "segment/sha256",
    "vs": "abababababababababababababababababababababababababababababababab"
  },
  {
    "n": "segment/codec",
    "vs": "h264"
  },
  {
    "n": "segment/projection",
    "vs": "flat"
  },
  {
    "n": "segment/clock",
    "vs": "estimated"
  },
  {
    "n": "segment/uncertainty",
    "u": "s",
    "v": 0.02
  }
]
```

## optimist/mark/v1

`s4s/v1/optimist/mark/v1/D017/1/periodic`

```json
[
  {
    "bt": 1796083200,
    "n": "meta/boot_id",
    "vs": "boot-d017-20261201-a"
  },
  {
    "n": "meta/seq",
    "u": "count",
    "v": 42
  },
  {
    "n": "gps/fix",
    "v": 0
  },
  {
    "n": "wind/spd",
    "u": "m/s",
    "v": 5.2
  }
]
```

## optimist/mark/v2

`s4s/v1/optimist/mark/v2/D018/2/periodic`

```json
[
  {
    "bt": 1796083200,
    "n": "meta/boot_id",
    "vs": "boot-d017-20261201-a"
  },
  {
    "n": "meta/seq",
    "u": "count",
    "v": 42
  },
  {
    "n": "gps/lat",
    "u": "lat",
    "v": 35.451
  },
  {
    "n": "gps/lon",
    "u": "lon",
    "v": 139.651
  },
  {
    "n": "wind/spd",
    "u": "m/s",
    "v": 5.1
  },
  {
    "n": "imu/ax",
    "u": "m/s2",
    "v": 0.0980665
  },
  {
    "n": "imu/ay",
    "u": "m/s2",
    "v": 0.196133
  },
  {
    "n": "imu/az",
    "u": "m/s2",
    "v": 9.80665
  }
]
```

## optimist/sailboat/v1

`s4s/v1/optimist/sailboat/v1/D019/0123/periodic`

```json
[
  {
    "bt": 1796083200,
    "n": "meta/boot_id",
    "vs": "boot-d017-20261201-a"
  },
  {
    "n": "meta/seq",
    "u": "count",
    "v": 42
  },
  {
    "n": "gps/lat",
    "u": "lat",
    "v": 35.45
  },
  {
    "n": "gps/lon",
    "u": "lon",
    "v": 139.65
  },
  {
    "n": "gps/spd",
    "u": "m/s",
    "v": 2.4
  },
  {
    "n": "tilt/heel",
    "u": "deg",
    "v": 6.2
  }
]
```

## optimist/starter/v1

`s4s/v1/optimist/starter/v1/D021/starter-1/event`

```json
[
  {
    "bt": 1796083200,
    "n": "meta/boot_id",
    "vs": "boot-d017-20261201-a"
  },
  {
    "n": "meta/seq",
    "u": "count",
    "v": 42
  },
  {
    "n": "event/name",
    "vs": "start_planned"
  },
  {
    "n": "event/seq",
    "u": "count",
    "v": 7
  },
  {
    "n": "race/id",
    "vs": "race-001"
  },
  {
    "n": "start/attempt",
    "u": "count",
    "v": 1
  },
  {
    "n": "start/scheduled_epoch",
    "u": "s",
    "v": 1796083510
  }
]
```

## optimist/starter/v2

`s4s/v1/optimist/starter/v2/48e41cc5-d063-4db1-a9ff-c87330aefe37/starter-1/event`

```json
[
  {
    "n": "meta/boot_id",
    "vs": "boot-a",
    "bt": 1796083512
  },
  {
    "n": "meta/seq",
    "u": "count",
    "v": 3
  },
  {
    "n": "event/name",
    "vs": "general_recall"
  },
  {
    "n": "race/id",
    "vs": "race-001"
  },
  {
    "n": "start/attempt",
    "v": 1,
    "u": "count"
  }
]
```

