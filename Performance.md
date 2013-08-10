## Test Environment
Test performed single threaded on an Intel Core i7 2.80 Ghz
Windows 7 64 Bit
Oracle Java 1.7.0_25

## Test Setup
* test code from [PerformanceTest.java](https://github.com/Domo42/saga-lib/blob/master/saga-lib-perftest/src/test/java/com/codebullets/sagalib/perftest/PerformanceTest.java)
* saga-lib default settings
* guice injector
* 100.000 messages handled

## Results
Max Time       : 595µs
Min            : 0µs
Mean           : 6.29971µs
Std. Deviation : 10.7851



## Description

## Raw Output
***************
    Single saga 100000 times handled
    Recorded 100000 records
    Max            : 595µs
    Min            : 0µs
    Mean           : 6.29971µs
    Std. Deviation : 10.785196517259198
    
    Value, Percentile, TotalCountIncludingThisValue
    
       0.000 0.000000000000         32
       2.000 0.250000000000      54860
       2.000 0.500000000000      54860
       3.000 0.625000000000      71835
       4.000 0.750000000000      80299
       5.000 0.812500000000      85009
      15.000 0.875000000000      88032
      22.000 0.906250000000      90661
      31.000 0.937500000000      93759
      36.000 0.953125000000      95505
      41.000 0.968750000000      97882
      41.000 0.976562500000      97882
      42.000 0.984375000000      98839
      42.000 0.988281250000      98839
      44.000 0.992187500000      99349
      45.000 0.994140625000      99429
      48.000 0.996093750000      99658
      50.000 0.997070312500      99736
      53.000 0.998046875000      99817
      56.000 0.998535156250      99859
      64.000 0.999023437500      99904
      73.000 0.999267578125      99928
      85.000 0.999511718750      99953
      97.000 0.999633789063      99964
     109.000 0.999755859375      99978
     113.000 0.999816894531      99982
     126.000 0.999877929688      99988
     200.000 0.999908447266      99991
     236.000 0.999938964844      99994
     256.000 0.999954223633      99996
     261.000 0.999969482422      99997
     263.000 0.999977111816      99998
     283.000 0.999984741211      99999
     283.000 0.999988555908      99999
     595.000 0.999992370605     100000
     595.000 1.000000000000     100000
    #[Mean    =        6.300, StdDeviation   =       10.785]
    #[Max     =      595.000, Total count    =       100000]
    #[Buckets =           10, SubBuckets     =         2048]