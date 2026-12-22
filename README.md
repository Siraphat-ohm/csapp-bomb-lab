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

เริ่มจาก disassamble phase_4

```bash
0x000000000040100c <+0>:	sub    rsp,0x18
0x0000000000401010 <+4>:	lea    rcx,[rsp+0xc]
0x0000000000401015 <+9>:	lea    rdx,[rsp+0x8]
0x000000000040101a <+14>:	mov    esi,0x4025cf
0x000000000040101f <+19>:	mov    eax,0x0
0x0000000000401024 <+24>:	call   0x400bf0 <__isoc99_sscanf@plt>
0x0000000000401029 <+29>:	cmp    eax,0x2
0x000000000040102c <+32>:	jne    0x401035 <phase_4+41>
0x000000000040102e <+34>:	cmp    DWORD PTR [rsp+0x8],0xe
0x0000000000401033 <+39>:	jbe    0x40103a <phase_4+46>
0x0000000000401035 <+41>:	call   0x40143a <explode_bomb>
0x000000000040103a <+46>:	mov    edx,0xe
0x000000000040103f <+51>:	mov    esi,0x0
0x0000000000401044 <+56>:	mov    edi,DWORD PTR [rsp+0x8]
0x0000000000401048 <+60>:	call   0x400fce <func4>
0x000000000040104d <+65>:	test   eax,eax
0x000000000040104f <+67>:	jne    0x401058 <phase_4+76>
0x0000000000401051 <+69>:	cmp    DWORD PTR [rsp+0xc],0x0
0x0000000000401056 <+74>:	je     0x40105d <phase_4+81>
0x0000000000401058 <+76>:	call   0x40143a <explode_bomb>
0x000000000040105d <+81>:	add    rsp,0x18
0x0000000000401061 <+85>:	ret
```

เห้นว่า phase_4 ให้ sscanf ลองหา format string

```bash
pwndbg> x/s 0x4025cf
0x4025cf:	"%d %d"
pwndbg>
```

ในข้อนี้รับ input 2 ตัวโดยที่ input ตัวแรกอยู่ที่ address [rsp+0xc] ตัวที่สอง [rsp+0x8]

ใน phase_4 มีเงื่อนไขที่ต้องผ่านคือ

```bash
0x000000000040102e <+34>:	cmp    DWORD PTR [rsp+0x8],0xe
0x0000000000401033 <+39>:	jbe    0x40103a <phase_4+46>
```

เงื่อนไขแรกจะ jump ก็ต่อเมื่อ [rsp+0x8] <= 14 ทำให้รู้ว่า input ตัวที่ 2 ต้อง <= 14 เพราะต้องข้าม explode_bomb

```bash
0x000000000040103a <+46>:	mov    edx,0xe
0x000000000040103f <+51>:	mov    esi,0x0
0x0000000000401044 <+56>:	mov    edi,DWORD PTR [rsp+0x8]
0x0000000000401048 <+60>:	call   0x400fce <func4>
0x000000000040104d <+65>:	test   eax,eax
0x000000000040104f <+67>:	jne    0x401058 <phase_4+76>
0x0000000000401051 <+69>:	cmp    DWORD PTR [rsp+0xc],0x0
0x0000000000401056 <+74>:	je     0x40105d <phase_4+81>
0x0000000000401058 <+76>:	call   0x40143a <explode_bomb>
0x000000000040105d <+81>:	add    rsp,0x18
0x0000000000401061 <+85>:	ret
```

เงื่อนไขที่ 2 คือต้องทำให้หลังจาก call function func4 โดยใส่ [rsp+0x8] , 0, 0xe เป็น parmeter แล้วต้องทำให้ output ได้ 0 

```bash
┌ 62: sym.func4 (uint64_t arg1, int64_t arg2, int64_t arg3);
│ `- args(rdi, rsi, rdx)
│           0x00400fce      4883ec08       sub rsp, 8
│           0x00400fd2      89d0           mov eax, edx                ; arg3
│           0x00400fd4      29f0           sub eax, esi                ; arg2
│           0x00400fd6      89c1           mov ecx, eax
│           0x00400fd8      c1e91f         shr ecx, 0x1f
│           0x00400fdb      01c8           add eax, ecx
│           0x00400fdd      d1f8           sar eax, 1
│           0x00400fdf      8d0c30         lea ecx, [rax + rsi]
│           0x00400fe2      39f9           cmp ecx, edi                ; arg1
│       ┌─< 0x00400fe4      7e0c           jle 0x400ff2
│       │   0x00400fe6      8d51ff         lea edx, [rcx - 1]          ; int64_t arg3
│       │   0x00400fe9      e8e0ffffff     call sym.func4
│       │   0x00400fee      01c0           add eax, eax
│      ┌──< 0x00400ff0      eb15           jmp 0x401007
│      ││   ; CODE XREF from sym.func4 @ 0x400fe4(x)
│      │└─> 0x00400ff2      b800000000     mov eax, 0
│      │    0x00400ff7      39f9           cmp ecx, edi                ; arg1
│      │┌─< 0x00400ff9      7d0c           jge 0x401007
│      ││   0x00400ffb      8d7101         lea esi, [rcx + 1]          ; int64_t arg2
│      ││   0x00400ffe      e8cbffffff     call sym.func4
│      ││   0x00401003      8d440001       lea eax, [rax + rax + 1]
│      ││   ; CODE XREFS from sym.func4 @ 0x400ff0(x), 0x400ff9(x)
│      └└─> 0x00401007      4883c408       add rsp, 8
└           0x0040100b      c3             ret
```

ข้อนี้ใช้ IDA ในการช่วย decompile เป็น c

```c
int __fastcall phase_4(const char *s)
{
  int result; // eax
  int target; // [rsp+8h] [rbp-10h] BYREF
  int num; // [rsp+Ch] [rbp-Ch] BYREF

  if ( __isoc99_sscanf(s, format: "%d %d", &target, &num) != 2 || (unsigned int)target > 14 )
    explode_bomb();
  result = func4(a1: target, l: 0, r: 14);
  if ( result != 0 || num != 0 )
    explode_bomb();
  return result;
}
```

```c
int __fastcall func4(int a1, int l, int r)
{
  int med; // ecx
  int result; // eax

  med = (r - l) / 2 + l;
  if ( med > a1 )
    return 2 * func4(a1, l, r: med - 1);
  result = 0;
  if ( med < a1 )
    return 2 * func4(a1, l: med + 1, r) + 1;
  return result;
}
```

สังเกตุว่า num ต้องเป็น 0 และ target ก็ต้องเป็น 0 จะผ่านเงื่อนไขของ binary search พอดี

password : `0 0`

# Phase 5

```bash
pwndbg> disassemble phase_5
Dump of assembler code for function phase_5:
   0x0000000000401062 <+0>:	push   rbx
   0x0000000000401063 <+1>:	sub    rsp,0x20
   0x0000000000401067 <+5>:	mov    rbx,rdi
   0x000000000040106a <+8>:	mov    rax,QWORD PTR fs:0x28
   0x0000000000401073 <+17>:	mov    QWORD PTR [rsp+0x18],rax
   0x0000000000401078 <+22>:	xor    eax,eax
   0x000000000040107a <+24>:	call   0x40131b <string_length>
   0x000000000040107f <+29>:	cmp    eax,0x6
   0x0000000000401082 <+32>:	je     0x4010d2 <phase_5+112>
   0x0000000000401084 <+34>:	call   0x40143a <explode_bomb>
   0x0000000000401089 <+39>:	jmp    0x4010d2 <phase_5+112>
   0x000000000040108b <+41>:	movzx  ecx,BYTE PTR [rbx+rax*1]
   0x000000000040108f <+45>:	mov    BYTE PTR [rsp],cl
   0x0000000000401092 <+48>:	mov    rdx,QWORD PTR [rsp]
   0x0000000000401096 <+52>:	and    edx,0xf
   0x0000000000401099 <+55>:	movzx  edx,BYTE PTR [rdx+0x4024b0]
   0x00000000004010a0 <+62>:	mov    BYTE PTR [rsp+rax*1+0x10],dl
   0x00000000004010a4 <+66>:	add    rax,0x1
   0x00000000004010a8 <+70>:	cmp    rax,0x6
   0x00000000004010ac <+74>:	jne    0x40108b <phase_5+41>
   0x00000000004010ae <+76>:	mov    BYTE PTR [rsp+0x16],0x0
   0x00000000004010b3 <+81>:	mov    esi,0x40245e
   0x00000000004010b8 <+86>:	lea    rdi,[rsp+0x10]
   0x00000000004010bd <+91>:	call   0x401338 <strings_not_equal>
   0x00000000004010c2 <+96>:	test   eax,eax
   0x00000000004010c4 <+98>:	je     0x4010d9 <phase_5+119>
   0x00000000004010c6 <+100>:	call   0x40143a <explode_bomb>
   0x00000000004010cb <+105>:	nop    DWORD PTR [rax+rax*1+0x0]
   0x00000000004010d0 <+110>:	jmp    0x4010d9 <phase_5+119>
   0x00000000004010d2 <+112>:	mov    eax,0x0
   0x00000000004010d7 <+117>:	jmp    0x40108b <phase_5+41>
   0x00000000004010d9 <+119>:	mov    rax,QWORD PTR [rsp+0x18]
   0x00000000004010de <+124>:	xor    rax,QWORD PTR fs:0x28
   0x00000000004010e7 <+133>:	je     0x4010ee <phase_5+140>
   0x00000000004010e9 <+135>:	call   0x400b30 <__stack_chk_fail@plt>
   0x00000000004010ee <+140>:	add    rsp,0x20
   0x00000000004010f2 <+144>:	pop    rbx
   0x00000000004010f3 <+145>:	ret
```

ใช้ IDA ช่วยในการ decompile code กลับมาเป็น c

```c
unsigned __int64 __fastcall phase_5(const char *input)
{
  __int64 i; // rax
  _BYTE v4[8]; // [rsp+10h] [rbp-18h] BYREF
  unsigned __int64 v5; // [rsp+18h] [rbp-10h]

  v5 = __readfsqword(0x28u);
  if ( (unsigned int)string_length() != 6 )
    explode_bomb();
  for ( i = 0; i != 6; ++i )
    v4[i] = array_3449[input[i] & 0xF];
  v4[6] = 0;
  if ( (unsigned int)strings_not_equal(a1: v4, a2: "flyers") != 0 )
    explode_bomb();
  return __readfsqword(0x28u) ^ v5;
}
```

จะเห็นว่าสามารถเราสามารถ recovery ตัว input ได้ดังรูป

![](img/phase5.jpg)

จากนั้นเขียน program python เผื่อ recovery index ของ array_3449

```python
strings = "flyers"

t = "maduiersnfotvbyl"
pos = {ch: i for i, ch in enumerate(t)}

for s in strings:
    print(pos[s])
```

เราจะได้ input ที่ถูกต้องตามสมการ

```bash
|>  python3 c.py
9
15
14
5
6
7
```

สังเกตุว่า input ของเราไม่ได้อยู่ใน range ของ printable เลือก offset เป็น 0x30

```bash
strings = "flyers"

t = "maduiersnfotvbyl"
pos = {ch: i for i, ch in enumerate(t)}

for s in strings:
    print(chr(0x30 + pos[s]), end="")
```

password : `9?>567`

# Phase 6

ใช้ IDA ช่วยในการ decompile code กลับมาเป็น c

```c
__int64 __fastcall phase_6(__int64 a1)
{
  int *cur_num; // r13
  int outer; // r12d
  int inner; // ebx
  int *num_ptr; // rax
  __int64 i; // rsi
  node *p; // rdx
  int step; // eax
  int target; // ecx
  node *cur; // rbx
  node **pp; // rax
  node *j; // rcx
  node *nxt; // rdx
  int k; // ebp
  __int64 result; // rax
  int nums[6]; // [rsp+0h] [rbp-78h] BYREF
  char nums_end; // [rsp+18h] [rbp-60h] BYREF
  node *nodes[6]; // [rsp+20h] [rbp-58h] BYREF
  char nodes_end; // [rsp+50h] [rbp-28h] BYREF

  cur_num = nums;
  read_six_numbers(a1, a2: (__int64)nums);
  outer = 0;
  while ( 1 )
  {
    if ( (unsigned int)(*cur_num - 1) > 5 )
      explode_bomb();
    if ( ++outer == 6 )
      break;
    inner = outer;
    do
    {
      if ( *cur_num == nums[inner] )
        explode_bomb();
      ++inner;
    }
    while ( inner <= 5 );
    ++cur_num;
  }
  num_ptr = nums;
  do
  {
    *num_ptr = 7 - *num_ptr;
    ++num_ptr;
  }
  while ( num_ptr != (int *)&nums_end );
  for ( i = 0; i != 6; ++i )
  {
    target = nums[i];
    if ( target <= 1 )
    {
      p = &node1;
    }
    else
    {
      step = 1;
      p = &node1;
      do
      {
        p = p->next;
        ++step;
      }
      while ( step != target );
    }
    nodes[i] = p;
  }
  cur = nodes[0];
  pp = &nodes[1];
  for ( j = nodes[0]; ; j = nxt )
  {
    nxt = *pp;
    j->next = *pp++;
    if ( pp == (node **)&nodes_end )
      break;
  }
  nxt->next = nullptr;
  for ( k = 5; k != 0; --k )
  {
    result = cur->next->value;
    if ( cur->value < (int)result )
      explode_bomb();
    cur = cur->next;
  }
  return result;
}
```


ค่าของ node1 - node6 ใน global memory 
```bash
.data:00000000006032D0                 public node1
.data:00000000006032D0 ; node node1
.data:00000000006032D0 node1           node <14Ch, 1, offset node2>
.data:00000000006032D0                                         ; DATA XREF: phase_6:loc_401183↑o
.data:00000000006032D0                                         ; phase_6+B0↑o
.data:00000000006032E0                 public node2
.data:00000000006032E0 ; node node2
.data:00000000006032E0 node2           node <0A8h, 2, offset node3>
.data:00000000006032E0                                         ; DATA XREF: .data:node1↑o
.data:00000000006032F0                 public node3
.data:00000000006032F0 ; node node3
.data:00000000006032F0 node3           node <39Ch, 3, offset node4>
.data:00000000006032F0                                         ; DATA XREF: .data:node2↑o
.data:0000000000603300                 public node4
.data:0000000000603300 ; node node4
.data:0000000000603300 node4           node <2B3h, 4, offset node5>
.data:0000000000603300                                         ; DATA XREF: .data:node3↑o
.data:0000000000603310                 public node5
.data:0000000000603310 ; node node5
.data:0000000000603310 node5           node <1DDh, 5, offset node6>
.data:0000000000603310                                         ; DATA XREF: .data:node4↑o
.data:0000000000603320                 public node6
.data:0000000000603320 ; node node6
.data:0000000000603320 node6           node <1BBh, 6, 0>       ; DATA XREF: .data:node5↑o
```

![](./img/phase6.jpg)

เงื่อนไขที่จะทำให้ input ผ่าน

1. input ต้องเป็นเลข 6 ตัว ที่อยู่ในช่วง 1 - 6 และห้ามซ้ำกัน
2. input จะมีการสลับค่ากันจาก *num_ptr = 7 - *num_ptr;
3. input ต้องทำให้ค่าใน node1 - node6 เรียงจากมากไปน้อย

ค่าใน node ที่ควรเรียงคือ
node3, node4, node5, node6, node1, node2

สลับ order กลับ

```python
>>> [ 7 - i for i in [3,4,5,6,1,2] ]
[4, 3, 2, 1, 6, 5]
```

password คือ `4 3 2 1 6 5`