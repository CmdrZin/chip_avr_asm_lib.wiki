The FIFO_lib is a fairly generic FIFO implimentation. It uses a standard data struct to allow the user to use the same code to manage many FIFOs.  
In 'C', the struct would look like this.  

    #define SIZE  32  
    struct {  
        char[ SIZE ]    buff;  
        char            head;  
        char            tail;  
    }  

In asm, it's laid out this way.  

    .equ  SER_BUFF_SIZE  = 32  
    .DSEG  
    ser_in_buff:      .BYTE  SER_BUFF_SIZE  
    ser_in_fifo_head: .BYTE  1  
    ser_in_fifo_tail: .BYTE  1  
    .CSEG  

All registers are saved, so these functions can be called from an interrupt service routine.  

    Functions  
    fifo_get  
    	Get one byte from FIFO.  
    	input reg:   X    *buffer  
                     r19   buffer size  
    	output reg:  r17   data  
                     r18   Data valid..0:valid..1:no data  

    fifo_put  
    	Put one byte into FIFO.  
    	input reg:   X    *buffer  
                     r19   buffer size  
                     r17   data  
    	output reg:  none  
    NOTE: If the FIFO is FULL, the data is NOT stored.  Currently, no error is returned.  
