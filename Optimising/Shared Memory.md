Shared memory is divided into equally sized memory banks, which can be accessed simulataneously. 
For any memory load or store of n addresses that spans n distinct memory banks can be serviced simulataneously, ielding an effective bandwidth thia is n times as high as the bandwidth of a single bank. 

If, however ,multiple addresses of a memory request map to the same memor bank, than the accesses are serialised. 

Only exception is that when multiple threads in a warp address the same shared memory location, it results in a broadcast. 

Minimising bank conflicts: 

Each bank has a bandwidth of 32 bits, successive 32 bit words are assigned to successive banks. 

A warp is comprised of 32 threads, and the number of banks is also 32,

In more detail, the shared memory is comporomised from 32 banks that are organised such that successive 32 bit words map to successive banks. Each bank has a bandwidth of 32 bits per clock cycle. 

A shared memory request for a warp does not generate a bank conflict between two threads that access any address within the same 32 bit word (even though the two addresses fall in the same bank).

In that casem, the read request is answered with a broadcast, to the requesting threads and for write accessed, only one thread will manage t owrite. Who manages to write is undefined 