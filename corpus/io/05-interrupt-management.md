# Interrupt management

Deck: I/O and peripherals (`slides.io.pdf`), pages 18-22. Part: Linux Low-Level Programming Mechanics.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 18: Interrupt management

![page 18](pages/p018.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS

                                        Interrupt management
````

## p. 19: Interrupt controllers

![page 19](pages/p019.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS > INTERRUPT MANAGEMENT > INTERRUPT FLOW

Interrupt controllers
ABSTRACTION

• Interrupt request numbers belong to a global Linux
  namespace ( IRQn , n integer).
• They are assigned by Linux to each device interrupt pin
  in the system.
• You install your own interrupt handler to an IRQn via
   request_irq .

• The mapping from each device interrupt pins to an
   IRQn is called a domain.
PHYSICAL

• The physical implementation depends on the
  architecture.
• Interrupts are routed through IO interrupt controllers
  (e.g., x86 IOAPICs) and might be vectored (e.g., x86
  IDT)
````

## p. 20: Interrupt entry

![page 20](pages/p020.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS > INTERRUPT MANAGEMENT > INTERRUPT FLOW

Interrupt entry
• x86: At runtime, when an interrupt associated with vector 𝑣 arrives, the interrupt handler routine is executed. This
  uses the vector_irq array (practically speaking it returns the descriptor of the irq handler code and number)

   IDT[v]       = () → irqnd = vector_irq[cpu][v]
                       do_irq(irqnd)

• ARM: At runtime, any interrupt 𝑣 triggers the execution of a single handler

   handler = () → irqnd = desc(find_mapping(domain, read(IAR)))
                  do_irq(irqnd)

• The do_irq() redirects to a common flow_handler which handles level vs edge triggered interrupts
````

## p. 21: Level-triggered example

![page 21](pages/p021.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS > INTERRUPT MANAGEMENT > INTERRUPT FLOW

Level-triggered example
````

## p. 22: Registering an action

![page 22](pages/p022.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS > INTERRUPT MANAGEMENT > INTERRUPT FLOW

Registering an action
   static irqreturn_t handler(int irq, void *mydata) {
     ...
     // acquire locks on shared data
     // read/write from peripherals through MMIO
     // defer work
     // release lock
     return IRQ_HANDLED;
   }

   static int __init mydriver_init_module(void) {
     int ret = request_irq(MY_IRQN, handler, 0, "mydriver", NULL);
     if (ret)
       return ret;
     ...
   }
````
