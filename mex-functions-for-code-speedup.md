# mex functions

For code speedup we have developed matlab executable (mex) functions. These functions are written in C++, C and Fortran. These function main goal is to allow for code speedup in critical points.

# Array arithmetic and manipulation

### tools.array.mex.countNaN

Counts the number of NaN in a single or double array.
For arrays smaller than about a few thousands elements this function is considerably slower
compared with sum(isnan(Array),'all'). However, for arrays with >10,000 elements it is about a factor of two faster.

```matlab
a=rand(1e4,1); a(1000)=NaN;
tic; for I=1:1e5, cc=tools.array.mex.countNaN(a); end, toc
tic; for I=1:1e5, bb=sum(isnan(a)); end, toc
```

### tools.array.mex.countVal

Counts the number of elements equal to some value in a single or double array.
For arrays smaller than about a few thousands elements this function is considerably slower
compared with sum(Array=Val,'all'). However, for arrays with >10,000 elements it is about a factor of two faster.

```matlab
a=rand(1e4,1); a(1000)=2;
tic; for I=1:1e5, cc=tools.array.mex.countVal(a,2); end, toc
tic; for I=1:1e5, bb=sum(a==2); end, toc
```

### tools.array.sumInRange

### tools.array.sum2InRange

### tools.array.mex.squeezeSumCubeMatNorm

### tools.array.mex.squeezeSumAmultB_Dim12

### tools.array.onesExcept

### tools.array.onesCondition

### tools.array.bitsetFlag

### tools.array.bitand_array

### tools.array.bitor_array

### tools.array.cropMat

### 

# Celestial coordinates

