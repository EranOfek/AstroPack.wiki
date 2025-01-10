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

_tools.array.sumInRange_ uses _tools.array.mex.sumInRange_ to sum all values overall dimensions in an array that their value is in some range.
I.e.,
```
F=~isnan(A) & A>0.25 & A<0.75; S1=sum(A(F),'all'); N1=sum(F,'all');
```

For arrays with more than a few thousands elements, this function is x3 times faster than matlab
```
A=rand(1700,1700);
tic;for I=1:1:100, [S,N]=tools.array.sumInRange(A,0.25,0.75); end,toc
tic; for I=1:1:100, F=~isnan(A) & A>0.25 & A<0.75; S1=sum(A(F),'all'); N1=sum(F,'all'); end,toc
[N1-N]
[S1-S]
```

### tools.array.sum2InRange

_tools.array.sum2InRange_ uses _tools.array.mex.sum2InRange_ to sum the squares of all values overall dimensions in an array that their value is in some range.
I.e.,
```
F=~isnan(A) & A>0.25 & A<0.75; S2=sum(A(F).^2,'all'); N1=sum(F,'all');
```

For arrays with more than a few thousand elements, this function is x4 times faster than matlab
```
A=rand(1700,1700);
tic;for I=1:1:100, [S2,S,N]=tools.array.sum2InRange(A,0.25,0.75); end,toc
tic; for I=1:1:100, F=~isnan(A) & A>0.25 & A<0.75; S1=sum(A(F),'all'); N1=sum(F,'all'); end,toc
[N1-N], [S1-S]
tic; for I=1:1:100, F=~isnan(A) & A>0.25 & A<0.75; S2a=sum(A(F).^2,'all'); N1=sum(F,'all'); end,toc
[N1-N], [S2a-S2]
```

### tools.array.mex.squeezeSumCubeMatNorm

This function performs th operator:
```
squeeze(sum(WInt.*MatXcen,[1 2],'omitnan')).*Norm
```

For large arrays it is 10% to 30% faster compared with MATLAB:
```
MatXcen=rand(15,15);  
Norm=ones(1000,1);
WInt=imUtil.kernel2.gauss(ones(1000,1)+randn(1000,1));
tic;for I=1:10000, a=tools.array.mex.squeezeSumCubeMatNorm(WInt, MatXcen, Norm);end, toc
tic;for I=1:10000, b=squeeze(sum(WInt.*MatXcen,[1 2],'omitnan')).*Norm; end, toc        
max(abs(a-b)) 
```

### tools.array.mex.squeezeSumAmultB_Dim12

### tools.array.onesExcept

### tools.array.onesCondition

### tools.array.bitsetFlag

### tools.array.bitand_array

### tools.array.bitor_array

# Crops and cut subarrays

### imUtil.cut.image2cutouts

### tools.array.cropMat

### 

# Searche and find

### tools.find.mfind_bin (binary search on multiple columns)

### tools.find.mex.findEqual

find the indices of values in array equal to some value.

For arrays with more than 10,000 elements this function is x2 faster than find.
For smaller array it is slower compared with find.

```
A=rand(1e6,1);
A(1e5)=2;     
tic;for J=1:1:1e3, IM=find(A==2); end, toc
tic;for J=1:1:1e3, IM=tools.find.mex.findEqual(A,2); end, toc
```


### tools.find.mex.findLargerFirst

### tools.find.mex.findSmallerFirst

# Strings

### tools.string.mex.str2uint64

# Cells

### tools.cell.isempty_cell

### tools.cell.isnan_cell

# Celestial coordinates

# Histograms

### tools.hist.histcounts2regular_mex

### tools.hist.mex.histcounts1regular_mex

# Bits encoding

### tools.bit.bitEncode

# Checksums

### tools.checksum.mex_xxhash

### tools.checksum.mex_xxhashFile

# OS

### tools.os.mex.is_avx2_supported

### tools.os.mex.is_avx512_supported
