The store buffer is an important structure that helps to reduce the CPU latency due to waiting for the **store unit** to complete the write to the memory outside the CPU. Once a store operation is requested, the store unit simply *push the informations about the store into the buffer*, once that is completed the store unit become idle and is able to accept new operations. This allows the store unit to perform operations in 1 clock cycle.


## Buffer Fowarding 

If a store buffer is present in the CPU system, that means that the control unit, as soon as an entry (address + data) is pushed into the buffer, knows that the memory is now written (which is not true).

A subsequent load operation with the same address in the memory should return the updated value. The problem is that *the updated value is probably still stucked in the store buffer*, to overcome this, the strucure implements a bypass logic. The load address is compared against every buffer entry, if an hit is registred, the value of the latest store is simply brought to the load unit.


## Burst Buffer 

A problem arise in two use cases: 
* **Subsequent writes to the same memory address** (to fill a buffer for example)
* **Writes to sequential memory addresses** (to write arrays)

Those are store operations that benefit the most from burst based write transactions. The problem is that the *size of the burst can't be dynamic but it has to be known from the start*. A simple general purpouse store buffer doesn't allow this. 

A secondary buffer is adopted for this task. It's much larger and simpler than the normal store buffer since here value fowarding is not possible, so all the logic is concentrated in store capacity. This implies **RAW hazards that the hardware cannot handle**, the responsability for this is up to the programmer. 

This buffer works tightly with a custom CSR that specify the threshold value and the type of operation, once the capacity of the buffer match the threshold, a store operation is initiated. 

### To ensure the correct functionality of the buffer the programmer must: 
* Ensure that the burst buffer is empty.
* Set the CSR to the desired threshold value and operation type.
* Set the bit on CSR allows subsequent stores to push data into the burst buffer.
* Execute instructions.
* Ensure that the instructions are not dependent on stored values. 
* Check the CSR and wait until the buffer is empty.
* Clear the bit on CSR allows subsequent stores to push data into the burst buffer if not needed anymore.

After all those steps, the normal execution can resume. When working on arrays or I/O buffers needs to be filled, this type of mechanism is preferred over the normal store. This **save a lot of bus bandwidth** since only one handshake is required for transaction.


## Store Validation

Since the Apogeo CPU has an out of order execution pipeline, a reorder buffer is used to ensures precise interrupts. If an instruction that was executed before a store instruction has generated an exception or an interrupt arrived, the store must not be issued to the memory. On the contrary if no exceptions or interrupts were generated, all the stores in queue must be validated.

To validate entries, once the reorder buffer writes back the result of a store instruction, the *read pointer value is sent to the store buffer* and the *exception vector is checked* (that doesn't mean that the instruction has generated an exception but it's a method for carrying additional information without having a larger ROB), that will be compared against all the entries and if a match is registred, **if that happens, a valid bit is set**.

During an exception or interrupt, all the invalid (bit not set) entries are deleted by **setting the write pointer to the pointer of the last validated entry**.