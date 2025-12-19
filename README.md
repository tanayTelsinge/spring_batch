# spring_batch

Job - whole process can be of multiple steps.
Step - one part of job, can be of two types - Tasklet or Chunk.
Tasklet based Step - Interface called Tasklet is implemented, Spring Batch runs it in Transaction either ones or in loop.
Chunk based Step - processing number of items, looping over records in DB or file.

Chunk based Step:
- Item - individual thing we loop over (record in DB like account or order etc.).
(Million items = Chunk).

- Why Chunk?
- Processing million records in single tx is not good, we consider chunk eg. 1000 in one chunk.
- For each chunk, start tx -> process -> end.

Step Flow:

Step1                                                    Step2 
ItemReader (input or step)                               ItemReader

Item Processor (Business logic, (optional))              ItemProcessor

Item Writer (persisting the data)                        ItemWriter


How actual flow in One Step:
ItemReader and ItemProcessor is item based.
ItemWriter is chunk based.

Step1

For each chunk -> ItemReader.read() is called under 'n' items are read.
               -> For each item, ItemProcessor.process() is called.

All processed data is passed to ItemWriter.write(). (Why? we can optimize there, like batch inserts and flush etc.).



