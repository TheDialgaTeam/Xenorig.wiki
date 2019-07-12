## Sample Configuration
This is a sample configuration file from Xirorig v0.0.2.4.
```
{
  "DonateLevel": 5,
  "PrintTime": 10,
  "Safe": true,
  "Mode": 0,
  "Solo": {
    "WalletAddress": "IunrCHs082rMtO2IMwHx4cVHyUFeKM6w3zAt5zN83QayBOP16jqBU9"
  },
  "SoloProxies": [
    {
      "Host": "",
      "Port": 0,
      "WorkerId": ""
    }
  ],
  "Pools": [
    {
      "Host": "",
      "Port": 0,
      "WalletAddress": "",
      "WorkerId": ""
    }
  ],
  "Threads": [
    {
      "JobType": 0,
      "ThreadPriority": 2,
      "MiningPriority": 1,
      "ShareRange": false,
      "MinMiningRangePercentage": 0,
      "MaxMiningRangePercentage": 100
    }
  ]
}
```
### Donate Level (DonateLevel)
This is a compulsory setting that will set the time in minutes how long do you want to donate.
Minimum fee is 1% and Maximum is 100%.
Each round consist of 100 minutes. Setting 1% means that you will mine 99 minutes and 1 minutes for the dev.
This setting does absolutely nothing for now.

### Print Time (PrintTime)
This is a setting to set how long should it wait to print the hashrate report.

### Safe Mode (Safe)
This is a safe mode setting. By default, it will be set to true which will only allow X amount of threads to be used based on the number of processor you have. If you want to use more than what you have, set this to false.

### Mining Mode (Mode)
This allow you to change the mining mode of the miner.

0. = Solo
1. = Solo Proxy (Not implemented)
2. = Pool
3. = Pool Proxy (Not implemented)

### Solo Configuration (Solo)
This is where you configure which wallet you wish to mine to. It will automatically select the best seed to mine.
```
"Solo": {
  "WalletAddress": "IunrCHs082rMtO2IMwHx4cVHyUFeKM6w3zAt5zN83QayBOP16jqBU9"
},
```

### Solo Proxy Configuration (SoloProxies)
This is where you configure which proxy you wish to mine at. You are allowed to put in fail over proxy.
```
"SoloProxies": [
  {
    "Host": "",
    "Port": 0,
    "WorkerId": ""
  }
],
```

### Pools Configuration  (Pools)
This is where you configure which pool you wish to mine at. You are allowed to put in fail over pools.
```
"Pools": [
  {
    "Host": "pool.xir.aggressivegaming.org",
    "Port": 4444,
    "WalletAddress": "brjxVl3Ge1Sv60vXFDarqqQds5cxiS4Bec2p4Zld1v1yvslgY7caGebIF83mSb",
    "WorkerId": ""
  },
  {
    "Host": "pool.xir.aggressivegaming.org",
    "Port": 4445,
    "WalletAddress": "brjxVl3Ge1Sv60vXFDarqqQds5cxiS4Bec2p4Zld1v1yvslgY7caGebIF83mSb",
    "WorkerId": ""
  }
],
```

### Threads Configuration (Threads)
```
"Threads": [
  {
    "JobType": 0,
    "ThreadPriority": 2,
    "MiningPriority": 0,
    "ShareRange": true
  },
  {
    "JobType": 0,
    "ThreadPriority": 2,
    "MiningPriority": 0,
    "ShareRange": true
  }
]
```
Each block of { } is equal to 1 thread.
Inside each block, there are a few advanced settings you may want to tweak to your preference.

##### JobType
Job type is reserved for smart mining configuration. This is not supported in Xirorig v0.0.1.1.

0. = Random (Doing all operator)
1. = Addition (Doing only addition)
2. = Subtraction (Doing only subtraction)
3. = Multiplication (Doing only Multiplication)
4. = Division (Doing only Division)
5. = Modulus (Doing only Modulus)

##### ThreadPriority
0. = Low
1. = Below Normal
2. = Normal
3. = Above Normal
4. = High

##### MiningPriority
0. = Prefer Shares over Blocks
1. = Normal Behavior
2. = Prefer Blocks over Shares

##### ShareRange
This setting allow the threads to share the range so that each thread runs at a smaller range to mine on.
By setting it to false, it will always do the full range from 2 to the block difficulty/job difficulty depending on the mining priority. You may want to fine tune this.