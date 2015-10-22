    ABS     : FAIL (C: result[31], but should be S[31])
    ADD     : Pass
    ADDS    : Pass
    ADDSX   : Pass
    ADDX    : Pass
    AND     : Pass
    ANDN    : Pass
    ANYB    : Not Tested
    BOTONE  : Pass
    CLRB    : Pass
    CMP     : Pass
    CMPM    : Not Tested
    CMPR    : Pass
    CMPS    : Pass
    CMPSUB  : Pass
    CMPSX   : Pass
    CMPX    : Pass
    DECMOD  : Pass
    DECOD   : Pass
    GETBYTE : Not Tested
    GETD    : Pass
    GETNIB  : Not Tested
    GETS    : Pass
    SETWORD : Not Tested
    INCMOD  : Pass
    ISOB    : Pass
    MAX     : FAIL (C: S<D, but should be D<S)
    MAXS    : FAIL (C: S<D, but should be D<S)
    MERGEB  : Not Tested
    MERGEW  : Not Tested
    MIN     : Pass? (Z: result=0, but used to be S=0)
    MINS    : Pass? (Z: result=0, but used to be S=0)
    MOV     : Pass
    MOVBYTS : Pass
    MUL     : Not Tested
    MULS    : Not Tested
    MUXC    : Pass
    MUXNC   : Pass
    MUXNZ   : Pass
    MUXZ    : Pass
    NEG     : FAIL (C: result[31], but should be S[31])
    NEGC    : FAIL (C: result[31], but should be S[31])
    NEGNC   : FAIL (C: result[31], but should be S[31])
    NEGNZ   : FAIL (C: result[31], but should be S[31])
    NEGZ    : FAIL (C: result[31], but should be S[31])
    NOT     : Not Tested
    NOTB    : Pass
    OR      : Pass
    RCL     : FAIL (C: last bit rotated out, but should be D[31])
    RCR     : FAIL (C: last bit rotated out, but should be D[0])
    REV     : Pass
    ROL     : FAIL (C: last bit rotated out, but should be D[31])
    ROLBYTE : Not Tested
    ROLNIB  : Not Tested
    ROLWORD : Not Tested
    ROR     : FAIL (C: last bit rotated out, but should be D[0])
    SAL     : Not Tested
    SAR     : FAIL (C: last bit rotated out, but should be D[0])
    SETB    : Pass
    SETBC   : Pass
    SETBNC  : Pass
    SETBNZ  : Pass
    SETBYTE : Not Tested
    SETBZ   : Pass
    SETCZ   : Not Tested
    SETD    : Not Tested
    SETI    : Not Tested
    SETNIB  : Not Tested
    SETS    : Not Tested
    SETWORD : Not Tested
    SEUSSF  : Not Tested
    SEUSSR  : Not Tested
    SHL     : Not Tested
    SHR     : Not Tested
    SPLITB  : Not Tested
    SPLITW  : Not Tested
    SUB     : Not Tested
    SUBR    : Not Tested
    SUBS    : Not Tested
    SUBSX   : Not Tested
    SUBX    : Not Tested
    SUMC    : Not Tested
    SUMNC   : Not Tested
    SUMNZ   : Not Tested
    SUMZ    : Not Tested
    TEST    : Not Tested
    TESTB   : Not Tested
    TESTN   : Not Tested
    TOPONE  : Pass
    XOR     : Not Tested