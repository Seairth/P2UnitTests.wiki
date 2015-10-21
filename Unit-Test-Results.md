    ABS     : FAIL (C: result[31], but should be S[31])
    ADD     : Pass
    ADDS    : Pass
    ADDSX   : Pass
    ADDX    : Pass
    AND     : Pass
    ANDN    : Pass
    BOTONE  : Fail (different behavior for S=0 or #0)
    CMP     : Pass
    CMPS    : Pass
    CMPSUB  : Pass
    CMPSX   : Pass
    CMPX    : Pass
    DECMOD  : Pass
    DECOD   : Pass
    GETD    : Pass
    GETS    : Pass
    INCMOD  : Pass
    MAX     : FAIL (C: S<D, but should be D<S)
    MAXS    : FAIL (C: S<D, but should be D<S)
    MIN     : Pass? (Z: result=0, but used to be S=0)
    MINS    : Pass? (Z: result=0, but used to be S=0)
    MOV     : Pass
    MOVBYTS : Pass
    MUXC    : Pass
    MUXNC   : Pass
    MUXNZ   : Pass
    MUXZ    : Pass
    NEG     : FAIL (C: result[31], but should be S[31])
    NEGC    : FAIL (C: result[31], but should be S[31])
    NEGNC   : FAIL (C: result[31], but should be S[31])
    NEGNZ   : FAIL (C: result[31], but should be S[31])
    NEGZ    : FAIL (C: result[31], but should be S[31])
    OR      : Pass
    RCL     : FAIL (C: last bit rotated out, but should be D[31])
    RCR     : FAIL (C: last bit rotated out, but should be D[0])
    REV     : Pass
    ROL     : FAIL (C: last bit rotated out, but should be D[31])
    ROR     : FAIL (C: last bit rotated out, but should be D[0])
    TOPONE  : Pass
