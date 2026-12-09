# 01-linker-boot/ARM

Repository: https://github.com/polimi-aos-lab/aos-miosix.git, directory `01-linker-boot/ARM`.

## 01-linker-boot/ARM/boot_stage_0.s

````asm
	.syntax unified
	.cpu cortex-m4
	.thumb

/* Minimal interrupt vector table. Only the stack pointer and reset handler */
	.section .isr_vector
	.global __Vectors
__Vectors:
	.word  _stack_top
	.word  Reset_Handler

/* Reset vector. */
	.section .text
	.global Reset_Handler
	.type  Reset_Handler, %function
Reset_Handler:
	/* Copy .data from FLASH to RAM */
	ldr  r0, =_data
	ldr  r1, =_edata
	ldr  r2, =_etext
	cmp  r0, r1
	beq  nodata
dataloop:
	ldr  r3, [r2], #4
	str  r3, [r0], #4
	cmp  r1, r0
	bne  dataloop
nodata:
	/* Zero .bss */
	ldr  r0, =_bss_start
	ldr  r1, =_bss_end
	cmp  r0, r1
	beq  nobss
	movs r3, #0
bssloop:
	str  r3, [r0], #4
	cmp  r1, r0
	bne  bssloop
nobss:
	/* Call global contructors for C++ */
	/* Can't use r0-r3 as the callee doesn't preserve them */
	ldr  r4, =__init_array_start
	ldr  r5, =__init_array_end
	cmp  r4, r5
	beq  noctor
ctorloop:
	ldr  r3, [r4], #4
	blx  r3
	cmp  r5, r4
	bne  ctorloop
noctor:
	/* Continue the boot process in C++ */
	/* _Z11kernel_bootv is the C++ mangled name of function kernel_boot */
	bl   _Z11kernel_bootv
	.size	Reset_Handler, .-Reset_Handler
````

## 01-linker-boot/ARM/boot_stage_1.cpp

````cpp

#include "registers.h"

//Minimal code that blinks an LED on an stm32f4-discovery board
//PD14: red led

void delay()
{
	volatile int i;
	for(i=0;i<1000000;i++) ;
}

int kernel_boot()
{
	// Here we should continue the boot of the kernel
	// but for simplicity this is a self-contained example
	// that just stops in an infinite loop and blinks an LED
	RCC->AHB1ENR |= RCC_AHB1ENR_GPIODEN;
	GPIOD->MODER |= 1<<28;
	for(;;)
	{
		GPIOD->BSRR=1<<14;
		delay();
		GPIOD->BSRR=1<<(14+16);
		delay();
	}
}
````

## 01-linker-boot/ARM/linker.ld

````ld

ENTRY(Reset_Handler)

MEMORY
{
    flash(rx) : ORIGIN = 0x08000000, LENGTH =   1M
    ram(wx)   : ORIGIN = 0x20000000, LENGTH = 128K
}

_stack_top = 0x20000000+128*1024;

SECTIONS
{
    . = 0;
    
    .text :
    {
        /* Startup code must go at address 0 */
        KEEP(*(.isr_vector))
        *(.text)
        . = ALIGN(4);
        *(.rodata)
        
        /* Table of global constructors, for C++ */
        . = ALIGN(4);
        __init_array_start = .;
        KEEP (*(.init_array))
        __init_array_end = .;
    } > flash

    .data :
    {
        _data = .;
        *(.data)
        . = ALIGN(8);
        _edata = .;
    } > ram AT > flash
    _etext = LOADADDR(.data);

    _bss_start = .;
    .bss :
    {
        *(.bss)
        . = ALIGN(8);
    } > ram
    _bss_end = .;

    _end = .;
}
````

## 01-linker-boot/ARM/registers.h

````cpp

/*
 * Extremely simplified code to allow accessing peripheral registers of the
 * STM32F407VG microcontroller from C/C++
 * In a real application one would use the register definition in the CMSIS.
 */

#pragma once

#include <stdint.h>

/*
 * Reset and Clock Control. This peripheral is used to turn on the other peripherals
 */

typedef struct
{
  volatile uint32_t CR;
  volatile uint32_t PLLCFGR;
  volatile uint32_t CFGR;
  volatile uint32_t CIR;
  volatile uint32_t AHB1RSTR;
  volatile uint32_t AHB2RSTR;
  volatile uint32_t AHB3RSTR;
  uint32_t          RESERVED0;
  volatile uint32_t APB1RSTR;
  volatile uint32_t APB2RSTR;
  uint32_t          RESERVED1[2];
  volatile uint32_t AHB1ENR;
  volatile uint32_t AHB2ENR;
  volatile uint32_t AHB3ENR;
  uint32_t          RESERVED2;
  volatile uint32_t APB1ENR;
  volatile uint32_t APB2ENR;
} RCC_TypeDef;

#define RCC ((RCC_TypeDef *)0x40023800)
#define RCC_AHB1ENR_GPIOAEN  (0x00000001)
#define RCC_AHB1ENR_GPIODEN  (0x00000008)
#define RCC_APB1ENR_USART2EN (0x00020000)

/*
 * GPIO. This peripheral controls the GPIO ports
 */

typedef struct
{
  volatile uint32_t MODER;
  volatile uint32_t OTYPER;
  volatile uint32_t OSPEEDR;
  volatile uint32_t PUPDR;
  volatile uint32_t IDR;
  volatile uint32_t ODR;
  volatile uint32_t BSRR;
  volatile uint32_t LCKR;
  volatile uint32_t AFR[2];
} GPIO_TypeDef;

#define GPIOA ((GPIO_TypeDef *)0x40020000)
#define GPIOD ((GPIO_TypeDef *)0x40020C00)

/*
 * USART2. This peripheral is a serial port
 */

typedef struct
{
  volatile uint16_t SR;
  uint16_t          RESERVED0;
  volatile uint16_t DR;
  uint16_t          RESERVED1;
  volatile uint16_t BRR;
  uint16_t          RESERVED2;
  volatile uint16_t CR1;
  uint16_t          RESERVED3;
  volatile uint16_t CR2;
  uint16_t          RESERVED4;
  volatile uint16_t CR3;
  uint16_t          RESERVED5;
  volatile uint16_t GTPR;
  uint16_t          RESERVED6;
} USART_TypeDef;

#define USART2 ((USART_TypeDef *)0x40004400)

#define  USART_SR_RXNE    (0x0020)
#define  USART_SR_TXE     (0x0080)

#define  USART_CR1_RE     (0x0004)
#define  USART_CR1_TE     (0x0008)
#define  USART_CR1_RXNEIE (0x0020)
#define  USART_CR1_UE     (0x2000)

/*
 * NVIC. Nested vectored interrupt controller.
 * This peripheral controls all interrupts in the microcontroller
 */

typedef struct
{
   volatile uint32_t ISER[8];
} NVIC_Type;

#define NVIC ((NVIC_Type*)0xE000E100)
````
