# Welcome to the Allocation Dispatcher wiki!
## Objective
Intention was to design a framework which receives allocation messages once the client/auto allocation are done. These allocation are then sent to  FeesAndCharges service to calculate Fees and Charges. After fees and changes calculation the allocation response message is published to Response service which can be further implemented to dispatch the confirmation back to clients.
This is generic dispatcher framework that can be used to dispatch tasks. Batch and queue depth are controlled by the configuration parameters in the configuration file. Framework is efficient as possible to handle large number of requests arriving at AllocationSource. Parallelism is configurable for AllocationDispather and performance increases with more number of thread. AlloactionDispather is a Thread and with little modification on the caller program multiple dispatcher can be initiated. 
AllocationDispather uses Threadpool for performance improvement. Performance Test Results At the end of Report

## Performance Output
System Specification – 
* IntelCore(i5) CPU @2.60GHz, Ram - 8GB, 64-bit OS 
* CPU – 4 Cores
* OS – Windows 10

Performance with Single Thread  
>Total Processing Time Batch -> 1, ProcessingTime -> 215081ms  
Total Processing Time Batch -> 2, ProcessingTime -> 216073ms  
Total Processing Time Batch -> 3, ProcessingTime -> 215712ms  
Total Processing Time Batch -> 4, ProcessingTime -> 214782ms  
Total Processing Time Batch -> 5, ProcessingTime -> 215186ms  
Input -  
Message per Run -> 100000, Batch Size -> 100, TotalAvgTime -> 215367ms, TotalRuns -> 5

Performance with Two Threads  
>Total Processing Time Batch -> 2, ProcessingTime -> 109147ms  
Total Processing Time Batch -> 3, ProcessingTime -> 109082ms  
Total Processing Time Batch -> 4, ProcessingTime -> 108934ms  
Total Processing Time Batch -> 5, ProcessingTime -> 109225ms  
Input -  
Message per Run -> 100000, Batch Size -> 100, TotalAvgTime -> 108986ms, TotalRuns -> 5  

Performance with Four Threads  
>Total Processing Time Batch -> 1, ProcessingTime -> 55342ms  
Total Processing Time Batch -> 2, ProcessingTime -> 55803ms  
Total Processing Time Batch -> 3, ProcessingTime -> 55663ms  
Total Processing Time Batch -> 4, ProcessingTime -> 55642ms  
Total Processing Time Batch -> 5, ProcessingTime -> 55322ms  
Input -  
Message per Run -> 100000, Batch Size -> 100, TotalAvgTime -> 55554ms, TotalRuns -> 5  

Performance with Six Threads  
>Total Processing Time Batch -> 1, ProcessingTime -> 37486ms  
Total Processing Time Batch -> 2, ProcessingTime -> 37655ms  
Total Processing Time Batch -> 3, ProcessingTime -> 37382ms  
Total Processing Time Batch -> 4, ProcessingTime -> 37085ms  
Total Processing Time Batch -> 5, ProcessingTime -> 37228ms  
Input - Message per Run -> 100000, Batch Size -> 100, TotalAvgTime -> 37367ms, TotalRuns -> 5  

Performance with Eight Threads  
>Total Processing Time Batch -> 1, ProcessingTime -> 28541ms   
Total Processing Time Batch -> 2, ProcessingTime -> 28441ms  
Total Processing Time Batch -> 3, ProcessingTime -> 28359ms  
Total Processing Time Batch -> 4, ProcessingTime -> 28636ms  
Total Processing Time Batch -> 5, ProcessingTime -> 28794ms  
Input -  
Message per Run -> 100000, Batch Size -> 100, TotalAvgTime -> 28554ms, TotalRuns -> 5 