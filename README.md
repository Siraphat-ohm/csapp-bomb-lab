This is an x86-64 bomb for self-study students. 

นายสิรภัทร ทัพภะ 67105044409

# Phase 1 

เริ่มจาก disassemble ตัว main function ก่อนจะได้ว่า

```bash
0x0000000000400da0 <+0>:     push   rbx
0x0000000000400da1 <+1>:     cmp    edi,0x1
0x0000000000400da4 <+4>:     jne    0x400db6 <main+22>
0x0000000000400da6 <+6>:     mov    rax,QWORD PTR [rip+0x20299b]        # 0x603748 <stdin@@GLIBC_2.2.5>
0x0000000000400dad <+13>:    mov    QWORD PTR [rip+0x2029b4],rax        # 0x603768 <infile>
0x0000000000400db4 <+20>:    jmp    0x400e19 <main+121>
0x0000000000400db6 <+22>:    mov    rbx,rsi
0x0000000000400db9 <+25>:    cmp    edi,0x2
0x0000000000400dbc <+28>:    jne    0x400df8 <main+88>
0x0000000000400dbe <+30>:    mov    rdi,QWORD PTR [rsi+0x8]
0x0000000000400dc2 <+34>:    mov    esi,0x4022b4
0x0000000000400dc7 <+39>:    call   0x400c10 <fopen@plt>
0x0000000000400dcc <+44>:    mov    QWORD PTR [rip+0x202995],rax        # 0x603768 <infile>
0x0000000000400dd3 <+51>:    test   rax,rax
0x0000000000400dd6 <+54>:    jne    0x400e19 <main+121>
0x0000000000400dd8 <+56>:    mov    rcx,QWORD PTR [rbx+0x8]
0x0000000000400ddc <+60>:    mov    rdx,QWORD PTR [rbx]
0x0000000000400ddf <+63>:    mov    esi,0x4022b6
0x0000000000400de4 <+68>:    mov    edi,0x1
0x0000000000400de9 <+73>:    call   0x400c00 <__printf_chk@plt>
0x0000000000400dee <+78>:    mov    edi,0x8
0x0000000000400df3 <+83>:    call   0x400c20 <exit@plt>
0x0000000000400df8 <+88>:    mov    rdx,QWORD PTR [rsi]
0x0000000000400dfb <+91>:    mov    esi,0x4022d3
0x0000000000400e00 <+96>:    mov    edi,0x1
0x0000000000400e05 <+101>:   mov    eax,0x0
0x0000000000400e0a <+106>:   call   0x400c00 <__printf_chk@plt>
0x0000000000400e0f <+111>:   mov    edi,0x8
0x0000000000400e14 <+116>:   call   0x400c20 <exit@plt>
0x0000000000400e19 <+121>:   call   0x4013a2 <initialize_bomb>
0x0000000000400e1e <+126>:   mov    edi,0x402338
0x0000000000400e23 <+131>:   call   0x400b10 <puts@plt>
0x0000000000400e28 <+136>:   mov    edi,0x402378
0x0000000000400e2d <+141>:   call   0x400b10 <puts@plt>
0x0000000000400e32 <+146>:   call   0x40149e <read_line>
0x0000000000400e37 <+151>:   mov    rdi,rax
0x0000000000400e3a <+154>:   call   0x400ee0 <phase_1>
0x0000000000400e3f <+159>:   call   0x4015c4 <phase_defused>
0x0000000000400e44 <+164>:   mov    edi,0x4023a8
0x0000000000400e49 <+169>:   call   0x400b10 <puts@plt>
0x0000000000400e4e <+174>:   call   0x40149e <read_line>
0x0000000000400e53 <+179>:   mov    rdi,rax
0x0000000000400e56 <+182>:   call   0x400efc <phase_2>
0x0000000000400e5b <+187>:   call   0x4015c4 <phase_defused>
0x0000000000400e60 <+192>:   mov    edi,0x4022ed
0x0000000000400e65 <+197>:   call   0x400b10 <puts@plt>
0x0000000000400e6a <+202>:   call   0x40149e <read_line>
0x0000000000400e6f <+207>:   mov    rdi,rax
0x0000000000400e72 <+210>:   call   0x400f43 <phase_3>
0x0000000000400e77 <+215>:   call   0x4015c4 <phase_defused>
0x0000000000400e7c <+220>:   mov    edi,0x40230b
0x0000000000400e81 <+225>:   call   0x400b10 <puts@plt>
0x0000000000400e86 <+230>:   call   0x40149e <read_line>
0x0000000000400e8b <+235>:   mov    rdi,rax
0x0000000000400e8e <+238>:   call   0x40100c <phase_4>
0x0000000000400e93 <+243>:   call   0x4015c4 <phase_defused>
0x0000000000400e98 <+248>:   mov    edi,0x4023d8
0x0000000000400e9d <+253>:   call   0x400b10 <puts@plt>
0x0000000000400ea2 <+258>:   call   0x40149e <read_line>
0x0000000000400ea7 <+263>:   mov    rdi,rax
0x0000000000400eaa <+266>:   call   0x401062 <phase_5>
0x0000000000400eaf <+271>:   call   0x4015c4 <phase_defused>
0x0000000000400eb4 <+276>:   mov    edi,0x40231a
0x0000000000400eb9 <+281>:   call   0x400b10 <puts@plt>
0x0000000000400ebe <+286>:   call   0x40149e <read_line>
0x0000000000400ec3 <+291>:   mov    rdi,rax
0x0000000000400ec6 <+294>:   call   0x4010f4 <phase_6>
0x0000000000400ecb <+299>:   call   0x4015c4 <phase_defused>
0x0000000000400ed0 <+304>:   mov    eax,0x0
0x0000000000400ed5 <+309>:   pop    rbx
0x0000000000400ed6 <+310>:   ret
```

ต่อไปก็ไปก็ไป disassemble phase1 

```bash
0x0000000000400ee0 <+0>:     sub    rsp,0x8
0x0000000000400ee4 <+4>:     mov    esi,0x402400
0x0000000000400ee9 <+9>:     call   0x401338 <strings_not_equal>
0x0000000000400eee <+14>:    test   eax,eax
0x0000000000400ef0 <+16>:    je     0x400ef7 <phase_1+23>
0x0000000000400ef2 <+18>:    call   0x40143a <explode_bomb>
0x0000000000400ef7 <+23>:    add    rsp,0x8
0x0000000000400efb <+27>:    ret
```

เห็นได้ว่าก่อน call function strings_not_equal มีการเตรียม parameter ไว้สองตัวคือ rdi และ esi โดย register rdi คือ input ที่ user พิมพ์ก่อนเข้า phase 1 ส่วน esi เป็นการ address ที่ pointer ของ string ทำให้เดาได้ว่าน่าจะมีการเทียบ string กัน และถ้า string ตรงกันจะ jump กลับไปทำงานต่อที่ phase_1+23

วิธีที่ใช้หา string ใช้ 

```bash
pwndbg> x/s 0x402400
0x402400:       "Border relations with Canada have never been better."
pwndbg>
```

ทำให้รู้ว่า password ของ phase 1 ก็คือ Border relations with Canada have never been better.

# Phase 2

เริ่มจาก disassamble phase_2

```bash
0x0000000000400efc <+0>:	push   rbp
0x0000000000400efd <+1>:	push   rbx
0x0000000000400efe <+2>:	sub    rsp,0x28
0x0000000000400f02 <+6>:	mov    rsi,rsp
0x0000000000400f05 <+9>:	call   0x40145c <read_six_numbers>
0x0000000000400f0a <+14>:	cmp    DWORD PTR [rsp],0x1
0x0000000000400f0e <+18>:	je     0x400f30 <phase_2+52>
0x0000000000400f10 <+20>:	call   0x40143a <explode_bomb>
0x0000000000400f15 <+25>:	jmp    0x400f30 <phase_2+52>
0x0000000000400f17 <+27>:	mov    eax,DWORD PTR [rbx-0x4]
0x0000000000400f1a <+30>:	add    eax,eax
0x0000000000400f1c <+32>:	cmp    DWORD PTR [rbx],eax
0x0000000000400f1e <+34>:	je     0x400f25 <phase_2+41>
0x0000000000400f20 <+36>:	call   0x40143a <explode_bomb>
0x0000000000400f25 <+41>:	add    rbx,0x4
0x0000000000400f29 <+45>:	cmp    rbx,rbp
0x0000000000400f2c <+48>:	jne    0x400f17 <phase_2+27>
0x0000000000400f2e <+50>:	jmp    0x400f3c <phase_2+64>
0x0000000000400f30 <+52>:	lea    rbx,[rsp+0x4]
0x0000000000400f35 <+57>:	lea    rbp,[rsp+0x18]
0x0000000000400f3a <+62>:	jmp    0x400f17 <phase_2+27>
0x0000000000400f3c <+64>:	add    rsp,0x28
0x0000000000400f40 <+68>:	pop    rbx
0x0000000000400f41 <+69>:	pop    rbp
0x0000000000400f42 <+70>:	ret
```

ใน phase_2 จะมี function ที่ไว้อ่าน input จาก user คือ read_six_numbers เดาได้จากชื่อ function ว่าอ่านค่าตัวเลข 6 ตัว

![](img/phase2.jpg)

จาก disassemble phase_2 ทำให้รู้ว่า input ตัวแรกต้องเป็น 1 และ x2 ไปเรื่อยๆ จนครบ 6 รอบ ทำให้ได้ 

password คือ `1 2 4 8 16 32`

# Phase 3

เริ่มจาก disassamble phase_3

```bash
0x0000000000400f43 <+0>:	sub    rsp,0x18
0x0000000000400f47 <+4>:	lea    rcx,[rsp+0xc]
0x0000000000400f4c <+9>:	lea    rdx,[rsp+0x8]
0x0000000000400f51 <+14>:	mov    esi,0x4025cf
0x0000000000400f56 <+19>:	mov    eax,0x0
0x0000000000400f5b <+24>:	call   0x400bf0 <__isoc99_sscanf@plt>
0x0000000000400f60 <+29>:	cmp    eax,0x1
0x0000000000400f63 <+32>:	jg     0x400f6a <phase_3+39>
0x0000000000400f65 <+34>:	call   0x40143a <explode_bomb>
0x0000000000400f6a <+39>:	cmp    DWORD PTR [rsp+0x8],0x7
0x0000000000400f6f <+44>:	ja     0x400fad <phase_3+106>
0x0000000000400f71 <+46>:	mov    eax,DWORD PTR [rsp+0x8]
0x0000000000400f75 <+50>:	jmp    QWORD PTR [rax*8+0x402470]
0x0000000000400f7c <+57>:	mov    eax,0xcf
0x0000000000400f81 <+62>:	jmp    0x400fbe <phase_3+123>
0x0000000000400f83 <+64>:	mov    eax,0x2c3
0x0000000000400f88 <+69>:	jmp    0x400fbe <phase_3+123>
0x0000000000400f8a <+71>:	mov    eax,0x100
0x0000000000400f8f <+76>:	jmp    0x400fbe <phase_3+123>
0x0000000000400f91 <+78>:	mov    eax,0x185
0x0000000000400f96 <+83>:	jmp    0x400fbe <phase_3+123>
0x0000000000400f98 <+85>:	mov    eax,0xce
0x0000000000400f9d <+90>:	jmp    0x400fbe <phase_3+123>
0x0000000000400f9f <+92>:	mov    eax,0x2aa
0x0000000000400fa4 <+97>:	jmp    0x400fbe <phase_3+123>
0x0000000000400fa6 <+99>:	mov    eax,0x147
0x0000000000400fab <+104>:	jmp    0x400fbe <phase_3+123>
0x0000000000400fad <+106>:	call   0x40143a <explode_bomb>
0x0000000000400fb2 <+111>:	mov    eax,0x0
0x0000000000400fb7 <+116>:	jmp    0x400fbe <phase_3+123>
0x0000000000400fb9 <+118>:	mov    eax,0x137
0x0000000000400fbe <+123>:	cmp    eax,DWORD PTR [rsp+0xc]
0x0000000000400fc2 <+127>:	je     0x400fc9 <phase_3+134>
0x0000000000400fc4 <+129>:	call   0x40143a <explode_bomb>
0x0000000000400fc9 <+134>:	add    rsp,0x18
0x0000000000400fcd <+138>:	ret
```

หาว่า phase_3 รับ input อย่างไรทำได้ด้วยการดูว่า scanf ใช้ format อะไร

```bash
pwndbg> x/s 0x4025cf
0x4025cf:	"%d %d"
```

จะเห็นว่ารับ input 2 ตัว เป็น int

![](img/phase3.jpg)

จะเห็นว่าเงื่อนไขแรกที่เช็คก็คือ input ต้องอยู่ในช่วง 0 ถึง 7 ถ้าเกินนั้นจะ jump ไปที่ explode_bomb ในกรณีที่ไม่ jump จะ เขียน input ตัวแรกที่รับมาทำเป็น index แล้ว jump ไปตาม jumptable ที่ address [rax*8+0x402470] 

จากนั้นลองดูถ้าในแต่ละ case เช่น ที่ index 0 input ตัวที่ 2 ต้องมีค่าเป็น 207

จะได้ว่า password คือ

```
0 207
หรือ
1 311
หรือ
2 707
หรือ
3 256
หรือ
4 389
หรือ
5 206
หรือ
6 682
หรือ
7 327
```

# Phase 4

