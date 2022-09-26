Cece Ehgotz
9/26/22
Lab- RAID

1.What RAID level, number of drives and drive capacities should you use to get:
8 TB of storage and a 2x Read and Write speed gain? 
Raid level 0 (stripe set), 2 drives, and 4tb of drive size
8 TB of storage with fault tolerance allowing one drive to fail?
Raid 1 (mirror), 2 drives, and 8tb of drive size
3TB of storage 3X read speed, and fault tolerance allowing one drive to fail?
Raid level 5 (parity), 4 drives, and 1tb of drive size
2.You have been asked to create a RAID with 32 TB of storage using RAID 10. Describe two different configurations of drives and capacities of each. What are the advantages of one over the other? 
One configuration is 4 disks and 16tb of disk size that gives you 4x read and 2x write speed gain with 1-drive fail, another configuration is 8 disks and 8tb of disk size that gives you 8x read and 4x write speed gain with 1-drive fail. The advantage of using the last one is that it is faster read and write speed. 
3. You have five 1 TB drives and you want to make a fast RAID that is tolerant of some failures using them all. What is your configuration, capacity, and other details?
RAID 1e, 2tb of capacity, 3x read and write speed, 1-drive failure.
4. Your organization uses only RAID 10 (RAID 1+0) for its servers. You have been asked to upgrade the server by adding 40 TB of storage and have only 4 spots to install hard drives (bays) available in the server. What is your configuration?
Adding 4 disks with 20tb gives you 40tb and 4x read and 2x write speed gain with at least 1-drive failure.
Research Questions:
Choosing the right hardware for a particular system is a critical part of the process. There are an amazingly wide range of secondary storage options and features. These differences impact performance in different ways and have a dramatic impact on cost.

Most disk drives have cache.  Find and compare 2 hard drives of the same capacity with different cache sizes on the website newegg.com.  What other differences do they have? What may be the reason for this? 

8tb ironwolf with 256mb cache and 8tb WD Red plus with 128mb cache. They also have different RPMs and different sizes. I think they're different because they come in different sizes and you can only pick certain capacities based on the cache you have picked. 

Explain the difference between an SSD and Hard Drive. Compare and contrast 2 models from separate manufacturers (one from each of similar storage capacity).  Do a feature-to-feature comparison for at least 3 features using drives of the same size. 

An SSD has no moving parts but is more expensive while an Hard Drive has moving parts but is not as expensive. I found an SSD called Solidigm with 2TB and an Hard Drive called WD with 2TB, there is no cache speed available for the SSD but for the Hard drive it has 128MB, the SSD also does not have a RPM available but the hard drives is 5400 RPM

Find specifications that are similar and can be compared, like write speed.
The only similarities I can find is their capacity. 
Briefly describe the difference between SAN and NAS. 
The difference between NAS and SAN is that NAS can only use ethernet while SAN can use ethernet and fibre channels. 
Explain fragmentation / defragmentation as it pertains to disk drives. Fragmentation happens when data isn’t written close enough on the physical drive while defragmentation is piecing together the fragmented data to be closer. 
