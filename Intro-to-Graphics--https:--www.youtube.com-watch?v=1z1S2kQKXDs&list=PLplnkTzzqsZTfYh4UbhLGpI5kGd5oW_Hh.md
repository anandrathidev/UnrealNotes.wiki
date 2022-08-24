https://www.youtube.com/playlist?list=PLplnkTzzqsZTfYh4UbhLGpI5kGd5oW_Hh

Intro to Graphics 02 - Math Background
*   00:00 Math Background overview (Linear Algebra: vectors & matrices - a subset of chapter 2 of the book)
*   VECTORS: 
*   02:04 Vectors (1D - scalar [x]; 2D [x,y]; 3D [x,y,z]; 4D [x,y,z,w]; nD [x,y,z,w,...]; CG uses mostly 2D, 3D & 4D) 
*   03:47 Notation (column or vertical & transposed or horizontal) 
*   05:00 Meaning (on its own, it's entirely meaningless. Given a coordinate system [context], it can be: a position in space; direction and distance from origin [0,0,0,...])
*   10:53 Math Notation (lowercase letter with arrow on top; in CG it's usually a bold lowercase letter; for the scalars components: a tiny x, y, z besides the vector letter)
*   12:06 Length (notation |a| = sqrt(ax²+ay²+az²); unit vector |a| = 1 <- IMPORTANT)
*   12:55 Unit Vector (length = 1; used when we care only about direction; enables useful math operations)

  VECTOR OPERATIONS:
*   13:34 Basic Operations (arrow representation; a and -a point to opposite directions; addition = a+b; subtraction = a-b)
*   15:13 Dot Product (it's a scalar:>  a.b = ax+bx * ay+by * az+bz; so a.a = |a|²)
*   16:35 Arrow Projection (projection of a over > b = a.b/|b|; if |b| = 1, then projection = a.b)
*   18:28 Angle of Vectors (given angle θ of vectors a and b: a.b = |a||b| * cosθ; if |a| and |b| = 1, dot product a.b = cosθ)
*   19:30 Perpendicular Vectors (if θ = 90°, a.b = 0 because cosθ = 0; dot product of two perpendicular vectors is zero)
*   20:45 Dot Product Properties (cummulative: a.b = b.a; associative: (a.b).c = a.(b.c); and scalar multiplication: ka.b = a . kb = k(a.b) )
*   21:33 Cross Product (a x b: |a|*|b| = result is perpendicular to both vectors; in 2D it's a scalar = area of the polygon formed by the vectors)
*   26:18 Cross Product Properties (it does not behave as nicely as dot product: > a x b = -(b x a); (ka) x b = k(a x b); and a x (b+c) = a x b + a x c)

  MATRICES:
*   28:11 Notation (bold capital letter; members are lowercase with coordinates; 2D, 3D, and 4D are common in CG, typically 2x2, 3x3 and 4x4 but can be much larger: millions by millions)
*   30:43 Matrix by Vector Multiplication (the most common operation: Ab; used to transform vectors from one coordinate frame to another)
*   32:40 Matrix by Matrix Multiplication (AB != BA; not intuitive, take care!)  

Intro to Graphics 03 - Raster Images (Part1)
*   00:34 Raster Images (mosaic) VS Vector Images (just math)
*   05:37 Definition of Colors (visible wavelength spectrum); Eye Receptors (cones); colors do not exist universally, they're just our perception
*   11:14 RGB: The three color values in our visual system (Red, Green, Blue). We can represent them in the [0,1] range; color space
*   15:34 Low-Dynamic-Range (LDR) vs High-Dynamic-Range (HDR); how to store/represent them
*   22:26 Raster Image Storage (interleaved VS separated channels); popular file formats; image compression; animation
*   50:16 Raster Image in Memory (interleaved, scanline order, swizzled order - typically Z-shaped)
*   55:57 Questions / Closing thoughts

  
Intro to Graphics 04 - Raster Images (Part2)
*   00:44 Displays and Cameras (display's pixel intensity values are not evenly distributed, they use a simple exponential function: out = pow(in,  gamma); gamma is typically 2.2)
*   08:55 Gamma Correction (if out = pow(in,  gamma), then corrected_in = pow(desired_intensity, 1/gamma))
*   10:29 sRGB Standard (most popular standard, gamma is ≈ 2.2; we typically don't care about the actual gamma function implementation, just use the simpler approximation)
*   13:15 Display Devices (pixels and subpixels)
*   14:28 Cameras (sensors - photodetector arrays - only ONE color per pixel and some internal interpolation shenanigans; shutter implementation)
*   18:58 Pixels (think of it as the color value at the center; "a pixel is not a little square")
*   21:42 Alpha Blending (alpha means opacity; 0 is fully transparent, 1 is fully opaque; we use RGBA to store it; formulas)
*   32:22 Premultiplied Alpha vs Straight Alpha
*   37:40 Blending Modes (additive, difference, multiply, screen, divide... just look at Photoshop)
*   47:06 Closing Thoughts
  

Intro to Graphics 05 - 2D Transformations
*   00:16 Basic 2D Affine Transformations: Translation, Rotation, Scale, skew 
*   05:03 Translation (sum of vectors: p' = p + t) 
*   06:25 Scale (multiplication by a scalar: p' = sp)
*   08:10 Rotation (multiplication by a matrix: p' = Rp) R = rotation matrix
*   Anti clock wise rotation: 
>   [p'x / p'y]   =  px [sin@ / cos@ ] + py [ -sin@ / cos@ ]
>   [p'x / p'y]   =  [[cos@ ,-sin@]  . [px  py] 
>                    [ sin@ , cos@ ]] 
  Clock wise rotation: 
>   [p'x / p'y]   =  [[cos@ , sin@]  . [px  py] 
>                    [ -sin@ , cos@ ]] 

*  14:22 The Rotation Matrix (it's an orthogonal matrix; the column vectors are perpendicular to each other; its transpose equals to its inverse)
*     not all orthogonal rotational matrix are perpendicular 
*     orthogonal = {rotational} U {reflection} 

  18:45 The Scale Matrix (we can represent non-uniform scale as a matrix: p' = Sp; scale matrices are diagonal)
   e.g [sx,0
         0, sy]
         
  19:57 Skew (it's the combination of rotation, scale, and negative rotation: Sk = R1 + S + R2)
>     p' = R1 . S . R2 . p 
>     Sk = R1 . S . R2 
>     p' = Sk. p
    
*    SVD takes a matricx M and seperates them into these 3 matrixes M = U S Vt = orthogonal rot . diagonal scale . orthogonal rot
*   21:39 SVD or Singular Value Decomposition (any matrix can be decomposed into Orthogonal, Diagonal, Orthogonal: M = USV^T)
*   23:29 Homogeneous Coordinates (any series of Transformations can be simplified to one single Matrix p' = Mp = RSTRSSRSTRRTSRTTS...p)
*      Homogeneous Coordinates little triock to make transformation as a Matrix Multiplication 

>      [px' ]       [ 1, 0, tx]  [px ]
>      [ py']   =   [ 0, 1, ty]  [py ]
>      [ 1  ]       [ 0, 0,  1 ] [ 1 ]
>      
>      p' = Mp = RSTRSSRSTRRTSRTTS...p
>      M = where  a, c, e .. are combined rotation scaling and Translation
>      [px' ]       [ a, c, e]  [px ]
>      [py' ]   =   [ b, d, f]  [py ]
>      [ 1  ]       [ 0, 0, 1]  [ 1 ]
     
     
*  32:30 Coordinate Frames
*   36:34 Positions vs Directions
     Direction Vector is vector ehih keep Direction constant with diffrent frame context 
     So Position Vector 
>      [px' ]       [ a, c, e]  [px ]
>      [py' ]   =   [ b, d, f]  [py ]
>      [ 1  ]       [ 0, 0, 1]  [ 1 ]

>      Direction Vector [without translation ]  
>      [px' ]       [ a, c, e]  [px ]
>      [py' ]   =   [ b, d, f]  [py ]
>      [ 0  ]       [ 0, 0, 1]  [ 0 ]
     
     
Intro to Graphics 06 - 3D Transformations
  4x4 matrix  
     [px' ]       [ a, d, g, j]  [px ]
     [py' ]   =   [ b, e, h, k]  [py ]
     [pz' ]       [ c, f, i, l]   [pz ]
     [ 1  ]       [ 0, 0, 0, 1]  [ 0 ]

scale:
     [px' ]       [ sx, 0, 0, 0]  [px ]
     [py' ]   =   [ 0, sy, 0, 0]  [py ]
     [pz' ]       [ 0, 0, sz, 0]  [pz ]
     [ 1  ]       [ 0, 0, 0,  1]  [ 1 ]

Translation:
     [px' ]       [ 1, 0, 0, tx]  [px ]
     [py' ]   =   [ 0, 1, 0, ty]  [py ]
     [pz' ]       [ 0, 0, 1, tz]  [pz ]
     [ 1  ]       [ 0, 0, 0,  1]  [ 1 ]

Rotation:
  Rx
>      [px' ]       [ 1   ,     0,    0,   0]  [px ]
>      [py' ]   =   [ 0   ,  cos@, sin@,   0]  [py ]
>      [pz' ]       [ 0   , -sin@, cos@,   0]  [pz ]
>      [ 1  ]       [ 0   ,     0,    0,   1]  [ 1 ]
  Ry
>      [px' ]       [ cos@,    0,  -sin@,    0]  [px ]
>      [py' ]   =   [ 0   ,    1,      0,    0]  [py ]
>      [pz' ]       [ sin@,    0,   cos@,    0]  [pz ]
>      [ 1  ]       [ 0   ,     0,     0,    1]  [ 1 ]

  Rz
>      [px' ]       [ cos@,  sin@,      0,    0]  [px ]
>      [py' ]   =   [-sin@,  cos@,      0,    0]  [py ]
>      [pz' ]       [    0,     0,      1,    0]  [pz ]
>      [ 1  ]       [    0,     0,      0,    1]  [ 1 ]

Translation
>      Yaw                               Pitch                         Roll
>     [ cosA,  sinA,      0, ]      [ cosB,    0,  -sinB,   ]   [ 1   ,     0,    0,  ]
>     [-sinA,  cosA,      0, ]      [ 0   ,    1,      0,   ]   [ 0   ,  cosG, sinG,  ]
>     [    0,     0,      1, ]      [ sinB,    0,   cosB,   ]   [ 0   , -sinG, cosG,  ]

R = RzA * RyB * RxG
>     [ cosA*cosB,  cosA*sinB*sinG - sinA*sinG,   cosA*sinB*cosG + sinA*sinG ]
>     [ sinA*cosB,  sinA*sinB*sinG + sinA*sinG,   cosA*sinB*cosG + sinA*sinG ] 
>     [ -sinA    ,  cosB*sinG                 ,   cosG * cosG                ] 

>   R = RzA * RyB * RxG !=  RyB * RxG * RzA .. etc 

Intro to Graphics 06 - 3D Transformations

![image](https://user-images.githubusercontent.com/15194725/185115378-5695a5c6-535e-4e88-9696-e6ec4060907b.png)

>      [ x' ]       [ 2/(r-l),       0,       0,    -2*l/(r-l)-1 ]  [ x ]
>      [ y' ]   =   [       0, 2/(t-b),       0,    -2*b/(t-b)-1 ]  [ y ]
>      [ z' ]       [       0,       0, 2/(f-n),    -2*n/(f-n)-1 ]  [ z ]
>      [ 1  ]       [       0,       0,       0,               1 ]  [ 1 ]


![image](https://user-images.githubusercontent.com/15194725/185117900-03c3937c-252a-481f-9503-6865437bca2b.png)

![image](https://user-images.githubusercontent.com/15194725/185118631-678327e5-3436-4778-8a9b-d624d1513df4.png)

![image](https://user-images.githubusercontent.com/15194725/185119419-43f61db2-101f-429b-a232-b9ba15960dca.png)

![image](https://user-images.githubusercontent.com/15194725/185119609-5fb1447c-1264-4625-b44e-bebc07080792.png)

Homogenious Co ordinates
![image](https://user-images.githubusercontent.com/15194725/185121930-a0270132-6ad4-49f4-9cfc-907e7cb593da.png)
![image](https://user-images.githubusercontent.com/15194725/185132045-af3ce3dc-6240-42d8-80a4-f77837f4eaff.png)
![image](https://user-images.githubusercontent.com/15194725/185134363-e97d2e80-094b-4381-9f4f-5a7230f62b46.png)

>      [ x' ]       [    n,    0,     0,    0]  [ 2/(r-l),       0,       0,    -2*l/(r-l)-1 ]  [ x ]
>      [ y' ]   =   [    0,    n,     0,    0]  [       0, 2/(t-b),       0,    -2*b/(t-b)-1 ]  [ y ]
>      [ z' ]       [    0,    0,   n+f,  -fn]  [       0,       0, 2/(f-n),    -2*n/(f-n)-1 ]  [ z ]
>      [ 1  ]       [    0,    0,     0,     ]  [       0,       0,       0,               1 ]  [ 1 ]

![image](https://user-images.githubusercontent.com/15194725/185135175-944f345b-9e14-4464-b632-dceedc26f571.png)

First Perspective Transformation , Then Orthogonal Projection.
![image](https://user-images.githubusercontent.com/15194725/185138407-4c71b98b-ec68-443a-8981-2cb55286ed98.png)


![image](https://user-images.githubusercontent.com/15194725/185431456-082c4ce1-1c80-4d3e-a76b-891c46fee990.png)
![image](https://user-images.githubusercontent.com/15194725/185432107-4a82c84f-9520-4167-98ae-eaa4acf6c3f2.png)

![image](https://user-images.githubusercontent.com/15194725/185432387-f11d5713-b1cf-4e33-afaa-3650bf324fd7.png)

![image](https://user-images.githubusercontent.com/15194725/185441785-3ef5b861-35ca-49c3-a70b-3cec384a2831.png)

Intro to Graphics 09 - Curves (Part 1)
Curves 
![image](https://user-images.githubusercontent.com/15194725/185517422-1b1624f7-d9cb-4893-8e3a-b4de754e01c3.png)
equations
![image](https://user-images.githubusercontent.com/15194725/185517625-6b72289e-ef84-48ac-b478-17f7596c9867.png)
![image](https://user-images.githubusercontent.com/15194725/185517907-abb2d92c-2ec7-45ed-b661-f4783453bd8b.png)
![image](https://user-images.githubusercontent.com/15194725/185518012-39e98374-0236-4f58-9069-c1d9813d5019.png)

Implicit vs Paramteric representation:
![image](https://user-images.githubusercontent.com/15194725/185518597-078b02a0-b526-466e-ae86-7bb382921ace.png)
![image](https://user-images.githubusercontent.com/15194725/185518930-51bc51a5-cbb0-4661-954e-54cc4086ae88.png)
![image](https://user-images.githubusercontent.com/15194725/185520654-a2193241-1b5c-40b1-9963-a7c3a0d48066.png)
![image](https://user-images.githubusercontent.com/15194725/185520823-6c3e67fb-73ae-4772-92ca-af9d19fe8147.png)
![image](https://user-images.githubusercontent.com/15194725/185521508-ad0ca317-bc6c-4e28-90b9-4587cd28243c.png)
![image](https://user-images.githubusercontent.com/15194725/185521970-ccacafd7-fa80-49c2-b6f9-3615136c4e1d.png)
![image](https://user-images.githubusercontent.com/15194725/185522195-c9b592e6-b49a-4e12-92f2-6d9afb8f05f4.png)
![image](https://user-images.githubusercontent.com/15194725/185522227-a64e097f-0904-432d-a91e-c9335931707d.png)
![image](https://user-images.githubusercontent.com/15194725/185522992-02742ca8-e5c6-4503-b6f8-0cdf8a9048ff.png)
![image](https://user-images.githubusercontent.com/15194725/185523033-eda5fd5a-e0e9-4999-a8d6-db7b78d7d4fd.png)
![image](https://user-images.githubusercontent.com/15194725/185523159-a80bda48-0912-471a-91b8-278ebafc42dd.png)
![image](https://user-images.githubusercontent.com/15194725/185523831-2cd6dc72-3d9e-46c6-843a-9ca51d7ac220.png)
![image](https://user-images.githubusercontent.com/15194725/185523956-d1f59cda-5ccf-4097-81c7-922828a1667a.png)
![image](https://user-images.githubusercontent.com/15194725/185524016-d53b26cb-f9a7-4cb2-bbc7-9f5f6b82ce26.png)
![image](https://user-images.githubusercontent.com/15194725/185524133-d0fd8330-50da-4819-8fa0-b45000cfb0e0.png)
![image](https://user-images.githubusercontent.com/15194725/185524192-ede0ebce-4983-4c36-ae53-611fd20e4865.png)
![image](https://user-images.githubusercontent.com/15194725/185524299-81cc2cb9-b69d-4706-91a8-ca5fc50fd7c3.png)
![image](https://user-images.githubusercontent.com/15194725/185524407-a1ab82f1-1e26-4043-a93c-e6b1c9d11eef.png)
![image](https://user-images.githubusercontent.com/15194725/185524497-3d755e8a-3652-4dd2-8d95-8cc3df38da09.png)
![image](https://user-images.githubusercontent.com/15194725/185524596-14023b17-6d93-45e7-826f-87b23275d389.png)
![image](https://user-images.githubusercontent.com/15194725/185524897-ed43dab5-70fe-4070-8e16-7277d9bf2420.png)
![image](https://user-images.githubusercontent.com/15194725/185525986-24783032-2953-481a-abe9-b76b6b167c04.png)
![image](https://user-images.githubusercontent.com/15194725/185526049-6c9475bb-53ed-47aa-8038-52dcbdd98093.png)
![image](https://user-images.githubusercontent.com/15194725/185526078-d4259c3b-15b5-4692-80ab-707085996c2c.png)
![image](https://user-images.githubusercontent.com/15194725/185526184-730f76ec-1eee-4fbd-bfbb-0c4347dbdd94.png)

C2 continuity = 2nd derivative is continues in direction and magnitude or direction as in change of C1 continuity is same. 
G2 continuity = 2nd derivative is continues in only direction and not magnitude
is also called curvature continuity as radius at that point 
![image](https://user-images.githubusercontent.com/15194725/185532327-cf45ff42-9f2c-4d04-9ae5-bd49756a50d6.png)

We don't visually care about C3 or beyond continuity 

Intro to Graphics 10 - Curves (Part 2)

![image](https://user-images.githubusercontent.com/15194725/185537575-c1938e6d-b6db-4a0a-8232-8bdd838c34e3.png)

Can rename parameters after derivation 
Cubic derivative = Quadratic 
Quadratic derivative = linear
![image](https://user-images.githubusercontent.com/15194725/185537655-c7b239ff-7769-4466-bbe8-0dc980a85f5c.png)

Piece wise Bezier curve 
![image](https://user-images.githubusercontent.com/15194725/185537905-8903c03c-d63c-4ba4-8a0d-50f84c9a3bbd.png)

Topic :Intermediate control points can be avoided .
Reparametrization : 4th order as 2nd order same shape. degree changed the speed of parameter
![image](https://user-images.githubusercontent.com/15194725/185539827-4b1e98f6-e226-40a8-ac33-4d0ac1b675e1.png)

Below Parameter Shift only 
![image](https://user-images.githubusercontent.com/15194725/185540104-b59109af-7b05-45c9-a95f-1b67a7a5c61d.png)

![image](https://user-images.githubusercontent.com/15194725/185540168-307f93ef-6e52-401e-a504-5ec55b8a0eca.png)

Bezier curve, more general form 
![image](https://user-images.githubusercontent.com/15194725/185548489-c41665f8-50eb-4a43-abc6-1d712c7e3d53.png)
![image](https://user-images.githubusercontent.com/15194725/185548531-c29967e3-bd46-4461-a8d0-2aee44b52eba.png)
![image](https://user-images.githubusercontent.com/15194725/185548649-a7cc8c6c-a464-4b66-8008-d399b52373d2.png)

Weighted avg of these points , if you change weights , i.e a(t) curve will change 
From
![image](https://user-images.githubusercontent.com/15194725/185548887-9731813a-5410-49dc-92fe-e22da148e96f.png)
To say 
![image](https://user-images.githubusercontent.com/15194725/185548954-4d4846fa-09e8-404b-ad3e-10431b776ac8.png)
More general form 
![image](https://user-images.githubusercontent.com/15194725/185549007-a87c838f-fc33-4d5c-9582-4902b041194c.png)

All weights MUST sum to 1 
![image](https://user-images.githubusercontent.com/15194725/185549113-d1a1ff93-0ced-49f5-8459-e430ccc1755f.png)

lets see why.
![image](https://user-images.githubusercontent.com/15194725/185549154-775a94e4-fc48-4a69-8248-ec8aae427548.png)

If weights do not add to 1 , they do not have Affine Variance 
![image](https://user-images.githubusercontent.com/15194725/185549355-8dda019c-0ab0-4094-ade0-94dbdd05f8fb.png)

Because we have a hidden control point 
![image](https://user-images.githubusercontent.com/15194725/185549477-e462b905-a900-47d8-9b1b-632022a92957.png)

 Other examples like B Splines 
![image](https://user-images.githubusercontent.com/15194725/185549709-59a7f306-9c5c-4e93-8834-4560335b6bf7.png)

B Splines example of Piece wise Bezier cubic curve.
B Splines are C2 Bezier curves
![image](https://user-images.githubusercontent.com/15194725/185549945-4d52e0a8-1ece-4a4b-a7c8-06b712011ac6.png)

What if weights dont add up to 1 
![image](https://user-images.githubusercontent.com/15194725/185550507-a8a86d15-0c4a-466f-bb6c-181cb153416e.png)

Normalize the weights:
![image](https://user-images.githubusercontent.com/15194725/185550650-7f16ffcd-90b0-4f50-b26d-dca4cca197b3.png)
![image](https://user-images.githubusercontent.com/15194725/185550754-9e7f33d5-2ea0-4ca3-8729-d5bba848324e.png)
![image](https://user-images.githubusercontent.com/15194725/185550868-5981ec31-8432-494f-b078-2286401bd384.png)
![image](https://user-images.githubusercontent.com/15194725/185551024-8c4ae6df-8ee3-4017-8cf6-21709a4f60ec.png)
![image](https://user-images.githubusercontent.com/15194725/185551092-89502b68-2f40-4aff-958c-41d7241c1c07.png)
![image](https://user-images.githubusercontent.com/15194725/185551117-fb4bbddf-0d11-413d-99bb-6477a7357c09.png)
![image](https://user-images.githubusercontent.com/15194725/185551279-3b84b1a7-edbe-470a-a3a7-2e6ff874ebcb.png)
![image](https://user-images.githubusercontent.com/15194725/185551324-3ab449d1-9ebb-4508-a720-2a746b27a104.png)

![image](https://user-images.githubusercontent.com/15194725/185551701-80e57fa6-f57d-4e29-99ee-7c5a0dcf915b.png)

 
![image](https://user-images.githubusercontent.com/15194725/185552402-dce10d32-4980-4512-a6d9-f331be75ab45.png)
![image](https://user-images.githubusercontent.com/15194725/185552434-62d85401-1a71-4783-aec4-3544d80c8fed.png)

Example of NURBS where control points are not on surface or being interpolated
![image](https://user-images.githubusercontent.com/15194725/185552908-eae5ecb6-8803-4a86-852b-66adeda2491c.png)
![image](https://user-images.githubusercontent.com/15194725/185553027-0b614189-1d1b-4a7e-b01c-071cd168057b.png)

Organic example of NURBS 
![image](https://user-images.githubusercontent.com/15194725/185553085-0e8ed400-a1ea-41d6-8dc9-6eb95d4da531.png)

![image](https://user-images.githubusercontent.com/15194725/185553473-45dae318-e30d-49d1-bd7e-05c4f50dc455.png)


![image](https://user-images.githubusercontent.com/15194725/185553693-173a1216-c3df-4f67-b1c4-5ce273d9791d.png)

Example of Interpolating Curve 
In case of CatMull curve between middle points are being interpolated outside external two points .
![image](https://user-images.githubusercontent.com/15194725/185575882-6979573e-1de1-46bf-96b8-1433a9d68bf8.png)

CatMull curve pyramid 
![image](https://user-images.githubusercontent.com/15194725/185598686-3ec60372-2df8-4c65-b790-7aac480ccb8b.png)

Deciding the paramtization value 

![image](https://user-images.githubusercontent.com/15194725/185603917-0e62cd08-f418-4359-a668-a4e310ebd7d7.png)

 
![image](https://user-images.githubusercontent.com/15194725/185604104-b9903791-320a-49d2-8aaf-4bdb2a455961.png)


![image](https://user-images.githubusercontent.com/15194725/185604493-dc3d66c7-d1d5-48dc-9c65-5aa6d9c6bfcb.png)

![image](https://user-images.githubusercontent.com/15194725/185604858-187d273c-66fa-40c7-9290-96e4050c345d.png)

![image](https://user-images.githubusercontent.com/15194725/185605075-ebdd6e6d-9d18-4fcb-901f-aad59a579b9f.png)

![image](https://user-images.githubusercontent.com/15194725/185605162-e9e5e35b-ee06-4c41-b984-43aaec69780b.png)

![image](https://user-images.githubusercontent.com/15194725/185605307-59a454db-9791-4f82-9da3-0beb3a36629f.png)


Intro to Graphics 11 - Surfaces


![image](https://user-images.githubusercontent.com/15194725/185614877-64f0d94a-f491-4de5-9e9f-43fac3576399.png)

![image](https://user-images.githubusercontent.com/15194725/185615157-34f92160-82d5-479c-b9d7-803db0245e86.png)

![image](https://user-images.githubusercontent.com/15194725/185615260-7c3ca6d4-b080-49a8-9ddf-43948f4db2c0.png)

Infinite plane 
![image](https://user-images.githubusercontent.com/15194725/185615489-ab4068de-1f56-4683-9030-7cf8a059e5fc.png)

![image](https://user-images.githubusercontent.com/15194725/185615694-d395c306-3aad-448b-bb13-8c98bc76ef09.png)

Beizer Patch, Two parameters T for curve & S for which between 4 curve 
![image](https://user-images.githubusercontent.com/15194725/185618405-32aa9438-b032-4d54-aac8-7d4f0d49a12e.png)

Place them wherever we want in space 

![image](https://user-images.githubusercontent.com/15194725/185618792-17b8d766-4dc7-49fa-ab86-89cdef7368b1.png)

Then Connect them 
![image](https://user-images.githubusercontent.com/15194725/185618872-f08cd914-971a-48ac-85ec-41b1fde721f1.png)

![image](https://user-images.githubusercontent.com/15194725/185618927-d945fa4a-f61f-49d7-a749-adf960d83738.png)

![image](https://user-images.githubusercontent.com/15194725/185624268-9ccc6bea-759a-4e41-94e6-d226601b963e.png)

Polygon meshes
![image](https://user-images.githubusercontent.com/15194725/185629714-a9835f5b-b648-47fa-ac78-583a7f4da34c.png)

![image](https://user-images.githubusercontent.com/15194725/185629865-17c73aa3-1cb0-4b69-972c-81e076ed19a7.png)

Some algos might need Edges but not required 
![image](https://user-images.githubusercontent.com/15194725/185630149-41d94280-ec47-4b54-b84f-a20be970cf64.png)

![image](https://user-images.githubusercontent.com/15194725/185630348-3b907ae0-f191-47c8-90af-d6fd4864d572.png)


![image](https://user-images.githubusercontent.com/15194725/185631664-809b5ad9-9e35-4844-acea-62e4e9acac15.png)

![image](https://user-images.githubusercontent.com/15194725/185638153-296dcf9b-5e6f-41e7-99f8-0bffc0c19ccf.png)

Intro to Graphics 12 - Triangular Meshes
![image](https://user-images.githubusercontent.com/15194725/185725391-58a5cdd5-ed1b-4cee-a809-22b1287a9c97.png)

![image](https://user-images.githubusercontent.com/15194725/185725447-49ee1cd1-d03b-4175-a80c-84463b8e7f8e.png)

But if point is inside triangle sum is equal to 1 (One). also all values are positive 
![image](https://user-images.githubusercontent.com/15194725/185727547-71e24e1c-15e4-4c20-bcab-49c9cedeec0c.png)

![image](https://user-images.githubusercontent.com/15194725/185727605-b266f099-a64f-4166-a445-2b64aed337ea.png)

![image](https://user-images.githubusercontent.com/15194725/185727618-8d06b066-03a6-4afa-bbfe-9547f4a0f228.png)

can also be used to interpolation color of pixel 
![image](https://user-images.githubusercontent.com/15194725/185727686-c60f55b0-03a9-4402-84fd-8a7916bb72e2.png)


Calculating Barycentric co ordinates 
![image](https://user-images.githubusercontent.com/15194725/185727750-45f46537-a25d-402c-b780-cb9d9969ef35.png)

![image](https://user-images.githubusercontent.com/15194725/185727790-ce8e4aa6-20f4-44e8-bef1-6f38676fc17f.png)

![image](https://user-images.githubusercontent.com/15194725/185727813-fc1c9b0d-af6b-48d0-a5fe-86f4e8d8441a.png)

![image](https://user-images.githubusercontent.com/15194725/185727889-feec4168-42c5-4f98-9a5b-e6b20b0d22d0.png)

GPU Drawing triangles 
![image](https://user-images.githubusercontent.com/15194725/185732767-d8f71534-22e5-4dac-bd3f-2516d2d76046.png)
![image](https://user-images.githubusercontent.com/15194725/185727878-5845acdb-8504-491f-a714-66a3ceb8e13e.png)

Some vertices occur twice or more some appear 6 times 
![image](https://user-images.githubusercontent.com/15194725/185733227-b56e8aa5-2503-43c6-acc7-710fd21bcbc0.png)

![image](https://user-images.githubusercontent.com/15194725/185733306-5b2440fa-6ac6-4f30-a8d1-374f84fda6a9.png)

![image](https://user-images.githubusercontent.com/15194725/185733329-dcae1cec-5496-4601-9144-19661de55405.png)

 
![image](https://user-images.githubusercontent.com/15194725/185733650-e336b031-94bc-4266-be29-d18c4d89d981.png)

![image](https://user-images.githubusercontent.com/15194725/185733775-0572c5c6-4901-44d9-adb6-d565c198c77a.png)

Most efficient in terms of storage
![image](https://user-images.githubusercontent.com/15194725/185733805-44da81c2-6736-4e3b-957f-35c0f860fa26.png)

Intro to Graphics 13 - Textures
Narrow def :image put on model 
![image](https://user-images.githubusercontent.com/15194725/185734609-d1e80ae1-3ed2-4748-ace9-c71a4fe40e45.png)
![image](https://user-images.githubusercontent.com/15194725/185734612-3704a56f-2d8f-4ebc-82af-5be7bd062d66.png)

Actual take object and map it to image , thats what texture mapping does
![image](https://user-images.githubusercontent.com/15194725/185738631-5a1efa8a-7cb4-4ac8-94ca-8aa6898a75d5.png)

![image](https://user-images.githubusercontent.com/15194725/185738691-4d49a3ea-bd11-4340-8be0-02d388ff978c.png)
![image](https://user-images.githubusercontent.com/15194725/185738738-02131b8b-a40d-48ce-846d-bf67c01adb75.png)
![image](https://user-images.githubusercontent.com/15194725/185740606-3cd3ead5-9b41-4266-9f5a-09701e011f3b.png)
![image](https://user-images.githubusercontent.com/15194725/185740639-b113418a-f6ac-46e5-bcbe-c74d2516fa33.png)

Take the nearest Texel 
![image](https://user-images.githubusercontent.com/15194725/185742576-52cdf6ff-6a18-41a4-be1a-c47074d01409.png)
![image](https://user-images.githubusercontent.com/15194725/185742874-82d9d6e3-e4d9-4689-a8d8-9dd204c82040.png)
![image](https://user-images.githubusercontent.com/15194725/185743167-16875a25-eeee-4169-97eb-1e18c2d3e0e4.png)
![image](https://user-images.githubusercontent.com/15194725/185743187-8cf5a713-f6dd-4f73-ae8d-2e8ed44d3e4b.png)
![image](https://user-images.githubusercontent.com/15194725/185743199-ef938d69-a3f3-4b30-a339-d31e912e8e4c.png)

![image](https://user-images.githubusercontent.com/15194725/185743250-915e8282-08f2-4f7c-a9bd-1c9345feb41a.png)
![image](https://user-images.githubusercontent.com/15194725/185743656-ce917b8f-93ba-42a0-8a95-b3b8d23c8b8a.png)

![image](https://user-images.githubusercontent.com/15194725/185743947-8bd4bba4-b04c-4ac7-9d9c-75bd9fa8ed65.png)

Flickering when picel is far . Why 
![image](https://user-images.githubusercontent.com/15194725/185744720-13206639-d923-43b4-b003-348a32787353.png)
Color changes if image is shifted see below
![image](https://user-images.githubusercontent.com/15194725/185744776-11525a06-b1f9-41de-b3ee-9f88fed3fd3a.png)
![image](https://user-images.githubusercontent.com/15194725/185744799-8a14ea16-137a-4f89-8583-7a1a7c3276e2.png)
![image](https://user-images.githubusercontent.com/15194725/185744811-6ddcb027-5678-4942-aec6-94a3ec7a9bbf.png)
This was reason for filter 
![image](https://user-images.githubusercontent.com/15194725/185744843-343b0a90-83a2-46de-a084-4dff6aad1f6a.png)
This can be very large , as object is moving away from camera 
expensive for 10x10 = 100 pixels 
![image](https://user-images.githubusercontent.com/15194725/185744744-9bd8c895-5b7f-420b-a9ba-83913e977dc0.png)

Pre Filtering 
![image](https://user-images.githubusercontent.com/15194725/185744700-7c7a40f8-622b-44ca-97d2-e3160fbc94c5.png)
![image](https://user-images.githubusercontent.com/15194725/185744974-ffd58eb0-1009-44a2-90ac-7d97ac414d28.png)

![image](https://user-images.githubusercontent.com/15194725/185746265-f5851c87-735b-4379-9a40-60d8d651c628.png)
Trilinear Filtering
![image](https://user-images.githubusercontent.com/15194725/185746357-0b512cbf-490b-4c07-8bd4-cf58733ab57e.png)


See the diff between Bilinear filter vs Minimap Tri Linear Filter
![image](https://user-images.githubusercontent.com/15194725/185746393-6e902133-0ca0-42d5-bf9e-cc6c2e87d1b5.png)
![image](https://user-images.githubusercontent.com/15194725/185746864-a634ed8a-3e73-4451-9849-c803b5cb2cdd.png)

Can we do better ?
If you take a pixel , it looks like this in texture space 
![image](https://user-images.githubusercontent.com/15194725/185746897-27b778a8-96ff-40d1-8549-f04895d3f554.png)
But filtering encapsulates that area with wights and calculates average.
that blurred the image bit too much 

We can do Anisotropic filtering minimisez overblur 
Anisotropic filtering  can be done by GPU Hardware 
![image](https://user-images.githubusercontent.com/15194725/185747005-0ce3c748-e2b1-418e-a380-1c8e69d4bf89.png)

![image](https://user-images.githubusercontent.com/15194725/185747178-bd1bed36-570b-46bc-9d5e-166e925091d0.png)

ptex solves biggest problem that is defining this mapping
![image](https://user-images.githubusercontent.com/15194725/185747185-0cc5bd90-2381-47d3-bdc1-f7e7beed70de.png)

Mesh Colors
![image](https://user-images.githubusercontent.com/15194725/185747237-1e508914-3448-4827-a72f-73dbd1907763.png)
![image](https://user-images.githubusercontent.com/15194725/185747243-27899ad3-3bf1-4c8d-a11b-adcadbc7c5f2.png)


Intro to Graphics 14 - Textures on the GPU

![image](https://user-images.githubusercontent.com/15194725/185747619-b1b55b0a-7515-4a2a-893a-2f22fa228471.png)
![image](https://user-images.githubusercontent.com/15194725/185747711-3594bed3-ad40-478a-85f1-c6fe2272ada1.png)

In GPU we provide ST coordinates GPU will convert to UV coordinates 
![image](https://user-images.githubusercontent.com/15194725/185747786-a11a99a4-7648-4cdb-8e21-c7607acf8a34.png)

![image](https://user-images.githubusercontent.com/15194725/185749022-97503623-c9d1-457b-a9b5-5a1bc11674e2.png)

For texture pixel outside texture 
1. clamp to egde
![image](https://user-images.githubusercontent.com/15194725/185749206-52259d87-51b0-4b9d-8151-856afe5a51b2.png)
2. repeat Default Mode
![image](https://user-images.githubusercontent.com/15194725/185749228-32467044-63cd-418b-a5e3-394343946d41.png)
3. Mirror repeat Mode
![image](https://user-images.githubusercontent.com/15194725/185749242-71d68c4c-c05c-4b36-b949-ef99e9eafba8.png)

![image](https://user-images.githubusercontent.com/15194725/185749765-cc69af2b-17bd-48a6-bf97-c77f1611967e.png)

can be accesed in vertex shader as well
![image](https://user-images.githubusercontent.com/15194725/185749938-8fefcb67-d7a7-47f6-81b5-d2399247c582.png)

![image](https://user-images.githubusercontent.com/15194725/185749965-5b10f8c6-23f7-4dbe-acee-827447616126.png)


![image](https://user-images.githubusercontent.com/15194725/185750808-abf72486-cad3-42ac-8807-f84d9d016799.png)
![image](https://user-images.githubusercontent.com/15194725/185751589-ba46c8e5-152a-4eb9-90ed-2048fcc4f9a6.png)
![image](https://user-images.githubusercontent.com/15194725/185751646-fbb68a4a-3e6a-4fcf-9052-e2ebfe99427e.png)

![image](https://user-images.githubusercontent.com/15194725/185752047-9f618eef-9e60-41d7-9ec4-87a71a32b4f2.png)

![image](https://user-images.githubusercontent.com/15194725/185752133-28a402f8-a7b8-4d6e-a497-1d06626ccb4f.png)

![image](https://user-images.githubusercontent.com/15194725/185752228-1b0df7a3-71d7-4064-b050-e43ca8b91714.png)

![image](https://user-images.githubusercontent.com/15194725/185752269-43379f7e-4f3d-41bb-8c49-43ddca211d55.png)
![image](https://user-images.githubusercontent.com/15194725/185752839-6f375f2e-23ef-4891-b179-3479c130ce96.png)
![image](https://user-images.githubusercontent.com/15194725/185752867-ff0d0378-917c-4285-bf2f-6209119a3ee5.png)
![image](https://user-images.githubusercontent.com/15194725/185752966-854392fe-627d-4f94-ae8f-fbca8de68789.png)

Intro to Graphics 15 - Shading

![image](https://user-images.githubusercontent.com/15194725/185753935-b43f9a7c-07ee-4596-8f8c-57dae17cc533.png)

![image](https://user-images.githubusercontent.com/15194725/185753958-f2808895-ddd3-4d82-b683-dd97d164507d.png)

![image](https://user-images.githubusercontent.com/15194725/185753996-6199f164-502c-410e-b5a2-c3e8381ea8f2.png)

Where is light coming from 
![image](https://user-images.githubusercontent.com/15194725/185754669-94f878d6-63ee-40da-8f96-03e5e5dedf46.png)
![image](https://user-images.githubusercontent.com/15194725/185754690-c8f80048-8955-48e7-acf2-123b603aa634.png)
![image](https://user-images.githubusercontent.com/15194725/185754696-f68ce48d-9384-4964-8554-67e6d1408ab8.png)
![image](https://user-images.githubusercontent.com/15194725/185754703-4ed8f75e-2795-4a2d-9d95-1135ad3f3f89.png)
![image](https://user-images.githubusercontent.com/15194725/185754747-6ace676a-144d-471e-beec-4d616966976f.png)

![image](https://user-images.githubusercontent.com/15194725/185754949-14499267-8568-4ffb-aad9-d150fa479282.png)

Light get spread if plane is rotated
![image](https://user-images.githubusercontent.com/15194725/185755045-0cc45069-f0ac-407f-b24f-cc122f66c7e3.png)


![image](https://user-images.githubusercontent.com/15194725/185755083-97a7de9f-d482-49bf-bae0-74afc8837f8b.png)
![image](https://user-images.githubusercontent.com/15194725/185755122-66d8d072-3719-4947-9573-fe618eb85819.png)
Bright
![image](https://user-images.githubusercontent.com/15194725/185755200-1d7ff2d2-85cf-435c-b167-dd6a5a916cfe.png)
Darker depens on this angle theta
![image](https://user-images.githubusercontent.com/15194725/185755214-ae14b277-912f-4bf6-be13-feb1dc94be7c.png)
![image](https://user-images.githubusercontent.com/15194725/185755248-7ad15c63-5276-413e-b680-cc58bf7ff778.png)
![image](https://user-images.githubusercontent.com/15194725/185755262-36937bb5-8de2-4a61-a44b-85ac6006f804.png)

![image](https://user-images.githubusercontent.com/15194725/185755378-20da6135-1691-4b68-bd27-1a2a175d443c.png)
![image](https://user-images.githubusercontent.com/15194725/185755658-a54e9208-7b60-4a37-8d1f-ca36eed24bf2.png)

Specular Reflections 
![image](https://user-images.githubusercontent.com/15194725/185755748-69f4e00a-bd86-482b-be57-abf0116f633b.png)
Moves
![image](https://user-images.githubusercontent.com/15194725/185755774-705794cb-c4fb-425f-b6f8-4f75d319bbce.png)

![image](https://user-images.githubusercontent.com/15194725/185756168-696d78fb-c11c-4195-bdef-170db9de6d98.png)

Ks = Magnitude
Alpha = Shape 
![image](https://user-images.githubusercontent.com/15194725/185756186-c879abed-84a7-4851-9830-04eb1278d6f1.png)
Take out I
![image](https://user-images.githubusercontent.com/15194725/185756287-00319961-740c-4210-9ee8-d4d9c2a1ae19.png)

Wont Source of light have effect on spectacular term ?
![image](https://user-images.githubusercontent.com/15194725/185756346-6e262da0-5151-41ec-abec-54d5473c714b.png)

Phong Material model has 1/cos@ There
![image](https://user-images.githubusercontent.com/15194725/185756394-f18c2419-df17-4465-a1d3-f4e222a91ce0.png)

![image](https://user-images.githubusercontent.com/15194725/185756457-4e159ca4-28ea-4a84-ba75-8cec083b66d4.png)
![image](https://user-images.githubusercontent.com/15194725/185756467-6d5293d8-0701-4eee-8136-a6620257eaa2.png)

![image](https://user-images.githubusercontent.com/15194725/185756484-d1965bba-2378-421c-a07d-29a28afd9ed0.png)

![image](https://user-images.githubusercontent.com/15194725/185756489-93589a52-7d81-4e09-8f7b-eb57a7255cd1.png)

![image](https://user-images.githubusercontent.com/15194725/185756552-cbe7d8db-9919-48b6-bc74-5398cdd4f953.png)


![image](https://user-images.githubusercontent.com/15194725/185756605-a4598ed8-588f-4110-997b-4ee5c62d3f35.png)
![image](https://user-images.githubusercontent.com/15194725/185756624-7dccdd61-cdae-4e27-871a-f6ddb35d161a.png)
![image](https://user-images.githubusercontent.com/15194725/185756636-532f11bc-26b5-4414-a4d9-684ef3c0564e.png)

![image](https://user-images.githubusercontent.com/15194725/185756703-759bd2f8-7391-40cf-bf7f-44d0ab0d1816.png)

![image](https://user-images.githubusercontent.com/15194725/185756723-cb37afff-114a-4427-b9fc-c1f56e413864.png)

![image](https://user-images.githubusercontent.com/15194725/185756803-4d5fe069-7c9a-40f6-8c5a-e01103b4e7aa.png)

Blinn is circular & Phong is bit elongated
![image](https://user-images.githubusercontent.com/15194725/185756852-34233104-84e5-4f03-8ce9-5b3c19a4727e.png)

Problem with 
![image](https://user-images.githubusercontent.com/15194725/185756926-6206ae93-4138-46bb-b5cd-a62287507762.png)

Ambient Light
![image](https://user-images.githubusercontent.com/15194725/185756965-910b8179-1a72-47e9-b11a-db221d729944.png)

![image](https://user-images.githubusercontent.com/15194725/185757008-4efc01c5-a2b7-450c-a69f-92d1470b1b2c.png)

![image](https://user-images.githubusercontent.com/15194725/185757023-4a8f13a5-6e39-472a-b009-311f9452fc42.png)

Only diff between Blinn & Phong is Angle Phi is Half in Blinn

![image](https://user-images.githubusercontent.com/15194725/185757690-1745b502-6d63-4a3c-8744-b02204d7371c.png)


![image](https://user-images.githubusercontent.com/15194725/185758177-9f4f199e-3d87-4165-8993-56664080c99f.png)


Intro to Graphics 16 - Shading Transformations

![image](https://user-images.githubusercontent.com/15194725/185772847-c62daf52-3fd6-4021-aa6d-4bb0139c11ef.png)
![image](https://user-images.githubusercontent.com/15194725/185772924-958da332-d5cc-42a0-a14b-ab4f25014a3d.png)

![image](https://user-images.githubusercontent.com/15194725/185773742-ec0145f7-06db-4a98-af4d-b1c8d7776614.png)

Why Surface normal is so good ?

![image](https://user-images.githubusercontent.com/15194725/185773851-a63df6c7-9e23-486d-8370-91a0dd25f4d3.png)
![image](https://user-images.githubusercontent.com/15194725/185774230-33f744ac-f0bf-48bb-9649-48e2b9fe5ef7.png)
![image](https://user-images.githubusercontent.com/15194725/185774242-7c1ff7a5-df36-4ab1-a799-81c8374c0992.png)

![image](https://user-images.githubusercontent.com/15194725/185774264-f50d00d7-ecf7-4df3-9c73-188226dc376a.png)

![image](https://user-images.githubusercontent.com/15194725/185774437-b5826345-c0ca-4674-a868-4887a637b3c0.png)

![image](https://user-images.githubusercontent.com/15194725/185774457-2926d3ea-792b-42b9-a168-92f721afcc54.png)

![image](https://user-images.githubusercontent.com/15194725/185776460-b865ba03-eb54-4799-8533-e4fd735f8071.png)

Not all normals are perpendicular to surface 
![image](https://user-images.githubusercontent.com/15194725/185776480-afbcea84-13d3-425f-8585-6a6157d6dd4b.png)

So need to apply inverse for Surface for Normals 
Proof
![image](https://user-images.githubusercontent.com/15194725/185776558-ecc6679a-7387-40d5-a850-5e12127f9d5e.png)

![image](https://user-images.githubusercontent.com/15194725/185776580-36815aec-4082-468a-9a2d-8223b5f605c3.png)
Inverse 
![image](https://user-images.githubusercontent.com/15194725/185776597-1f0495ff-eedd-48fe-b6c1-bc138a6d5956.png)

![image](https://user-images.githubusercontent.com/15194725/185776621-c71bcc75-b123-41fb-a12b-25a861fd847b.png)
![image](https://user-images.githubusercontent.com/15194725/185776632-0266e05e-ee5b-481b-9813-af7adf1a2ed5.png)

![image](https://user-images.githubusercontent.com/15194725/185776673-0370b89f-bf00-4770-9a9f-5ce7e1b590d8.png)

![image](https://user-images.githubusercontent.com/15194725/185776738-60f31b26-d8e2-4c15-9b33-b1cdfb3a7f18.png)

![image](https://user-images.githubusercontent.com/15194725/185776771-ea22167a-0b29-4520-b347-a3c0b948979c.png)

![image](https://user-images.githubusercontent.com/15194725/185776776-d004f2cb-910a-4dc4-817b-42f308d353f6.png)
![image](https://user-images.githubusercontent.com/15194725/185776817-54b50895-7c43-4299-a9eb-aea27c913dc3.png)

Why Inverse Transpose works 
![image](https://user-images.githubusercontent.com/15194725/185776841-67ed7464-1dc1-4c29-b77f-a72ccecb6bff.png)
![image](https://user-images.githubusercontent.com/15194725/185776852-aa229fab-6ab6-4bde-960c-46aa7ce7c8fd.png)

![image](https://user-images.githubusercontent.com/15194725/185777169-34789061-aa96-4e27-8feb-0c88851a43bc.png)

Intro to Graphics 17 - The Rendering Equation

Rendering Equation
![image](https://user-images.githubusercontent.com/15194725/185777367-ba653323-6655-4625-b68a-cf849a1e4fc3.png)

![image](https://user-images.githubusercontent.com/15194725/185777527-ab880197-b382-4372-99e9-2d3f5017766f.png)

Rough surface reflection
![image](https://user-images.githubusercontent.com/15194725/185777545-e231f633-bb65-4d21-80d4-d1c539d699ac.png)
![image](https://user-images.githubusercontent.com/15194725/185777622-dd4e53c5-2df4-49e0-8597-4aeb09da4af6.png)
![image](https://user-images.githubusercontent.com/15194725/185777681-547785c6-8b49-4d2e-87dc-7e19302f3b1b.png)
![image](https://user-images.githubusercontent.com/15194725/185777778-deef6582-b348-44d7-8099-5d66996d55b4.png)

![image](https://user-images.githubusercontent.com/15194725/185778337-21e25e8a-c21d-4e84-9d92-36ebff19ce17.png)

![image](https://user-images.githubusercontent.com/15194725/185783825-0038edd4-1a25-47a5-b5a3-f5ee17bdc553.png)

Change direction changes shape of reflection
![image](https://user-images.githubusercontent.com/15194725/185783858-9bdc0f0d-5d5d-494a-b61c-554a0b3229db.png)

we are interested din only Value corresponding to outgoing direction. 
![image](https://user-images.githubusercontent.com/15194725/185783903-bf979521-124c-4a6d-aa17-16f4e53413c5.png)

Same :
![image](https://user-images.githubusercontent.com/15194725/185783948-25444af3-235e-491e-bdf3-be4e88d2fb99.png)
![image](https://user-images.githubusercontent.com/15194725/185783975-da25ca38-eb0f-4b2b-b9be-1e72aa06bc26.png)
![image](https://user-images.githubusercontent.com/15194725/185784397-b83adece-2bcd-48d3-ae81-e6578282b9b4.png)
![image](https://user-images.githubusercontent.com/15194725/185817288-50c2903c-9a86-47c2-9768-fc39e9a59346.png)
![image](https://user-images.githubusercontent.com/15194725/185817400-00ca1bef-87c4-4976-a287-6cf7645d99ce.png)

![image](https://user-images.githubusercontent.com/15194725/185817824-3085619b-1cff-4d8e-977f-107a9c2a3901.png)

Lower value alpha smaller smaller , spectecal component gets larger 
Lower value alpha larger close to inf , spectecal component gets sharper 
![image](https://user-images.githubusercontent.com/15194725/185820166-a850375f-f619-44eb-8bc8-1ce08672946b.png)

![image](https://user-images.githubusercontent.com/15194725/185821176-d3653cc9-0f57-470b-ac36-dab8ede0ea22.png)

Intro to Graphics 18 - Rendering Algorithms
![image](https://user-images.githubusercontent.com/15194725/185825732-6655c780-2555-4265-9264-5fd30434f2e6.png)
After all transformations etc 
![image](https://user-images.githubusercontent.com/15194725/185825833-8aac5f59-938f-417a-bdd4-8627292022e6.png)
![image](https://user-images.githubusercontent.com/15194725/185827302-563620c3-5b31-409f-9598-7e9544fec4d7.png)
Issue 
![image](https://user-images.githubusercontent.com/15194725/185827396-4461cc98-0945-401e-a954-099d512cb2c8.png)
![image](https://user-images.githubusercontent.com/15194725/185827500-4c00e738-c600-4382-9679-38439198d946.png)

Most of GPU use ZBuffer Rastyerization
![image](https://user-images.githubusercontent.com/15194725/185827545-3f4cbdd7-52bb-4aa8-b202-da1efbb89336.png)

![image](https://user-images.githubusercontent.com/15194725/185827911-2f13d6ec-0fda-4b70-a148-4339c5c489aa.png)

![image](https://user-images.githubusercontent.com/15194725/185828008-e6e5ce5d-0713-4d09-89ff-8c0b4fcab118.png)
![image](https://user-images.githubusercontent.com/15194725/185829867-38512ac2-29d2-4f4c-9a0b-da33ee78a2b8.png)
![image](https://user-images.githubusercontent.com/15194725/185830128-afb66387-d8df-47cc-9e52-cac2ff5e1221.png)
![image](https://user-images.githubusercontent.com/15194725/185830382-f14c643f-acdb-4972-b22a-37eec18d2ec6.png)

A-Buffer rasterization
![image](https://user-images.githubusercontent.com/15194725/185830598-0b3c5f1c-07eb-4263-a5c7-83fd3c41b513.png)

![image](https://user-images.githubusercontent.com/15194725/185832137-ed3f0580-29ef-4c05-abc6-090aa6b354d3.png)
![image](https://user-images.githubusercontent.com/15194725/185832173-86192889-db74-4420-ad13-821fd3117348.png)
![image](https://user-images.githubusercontent.com/15194725/185832235-70953a9c-4693-46e1-881f-9ac5b133bb13.png)
![image](https://user-images.githubusercontent.com/15194725/185832363-b3b3b64f-d5ad-42e6-b513-0f0d2a1425b5.png)

RayTracing
![image](https://user-images.githubusercontent.com/15194725/185839383-2fefeaa4-bc66-4d19-976f-46a248e63a35.png)
![image](https://user-images.githubusercontent.com/15194725/185839451-776be207-8803-4a64-98cf-4b7be08f3985.png)
![image](https://user-images.githubusercontent.com/15194725/185839626-7cdc42f7-b2e5-43b8-a097-c2c0b5e07108.png)
![image](https://user-images.githubusercontent.com/15194725/185856672-9a2e5fb1-3843-4b44-8f0c-98531cb60b67.png)

If triangles are really large Ray tracing is catching up , However Rasterization is most efficient
![image](https://user-images.githubusercontent.com/15194725/185857440-4cabe00b-0249-4749-b4f2-80d2881bd0e9.png)
![image](https://user-images.githubusercontent.com/15194725/185857903-ef33857a-ebc4-4eca-ba4b-94b80f892f55.png)


![image](https://user-images.githubusercontent.com/15194725/185868881-b6ce0698-94b2-47e1-9995-b8ef9fcd540b.png)


Intro to Graphics 19 - Ray Tracing
In [mathematics](https://en.wikipedia.org/wiki/Mathematics), an implicit surface is a [surface](https://en.wikipedia.org/wiki/Surface_(geometry)) in [Euclidean space](https://en.wikipedia.org/wiki/Euclidean_space) defined by an equation

{\displaystyle F(x,y,z)=0.}{\displaystyle F(x,y,z)=0.}
An implicit surface is the set of [zeros](https://en.wikipedia.org/wiki/Zero_of_a_function) of a [function of three variables](https://en.wikipedia.org/wiki/Function_of_several_real_variables). [Implicit](https://en.wikipedia.org/wiki/Implicit_function) means that the equation is not solved for x or y or z.

![image](https://user-images.githubusercontent.com/15194725/185887239-e5ff3b38-fc66-4042-b007-231a47b24232.png)
![image](https://user-images.githubusercontent.com/15194725/185887299-519f5e45-5fb8-42cd-b53f-f415498da0d1.png)
![image](https://user-images.githubusercontent.com/15194725/185887370-73136996-ce50-42a4-8f65-236e890ccd04.png)


![image](https://user-images.githubusercontent.com/15194725/185894092-47b6a8cb-6215-4052-ae8b-1ef9b923abc4.png)
![image](https://user-images.githubusercontent.com/15194725/185894247-3703959c-9a15-4648-9637-2fa1a131d9a2.png)
![image](https://user-images.githubusercontent.com/15194725/185894465-569d6d0c-4298-4fdf-8c79-a29175856de5.png)
vector form 
![image](https://user-images.githubusercontent.com/15194725/185894538-993d2455-fc62-4517-9d8a-35addc7a0635.png)
![image](https://user-images.githubusercontent.com/15194725/185894590-1071309d-c123-4c82-8045-549f39ef14f4.png)
![image](https://user-images.githubusercontent.com/15194725/185894868-45ac17f2-884d-424c-aa28-4294281d306f.png)

![image](https://user-images.githubusercontent.com/15194725/185908520-5a8ace73-0df6-4457-a77a-ac9617d291a0.png)
will  have 2 roots
![image](https://user-images.githubusercontent.com/15194725/185908793-fcf4bd6d-00e6-444a-8379-e9e0c8c6032e.png)
![image](https://user-images.githubusercontent.com/15194725/185909017-4f6878ae-f478-490e-bc6a-06b803d89f48.png)
![image](https://user-images.githubusercontent.com/15194725/185909143-be3b7d29-79ba-4865-ba4c-e05a0b045cbe.png)
![image](https://user-images.githubusercontent.com/15194725/185909358-1b8efa88-a833-435d-8d1b-8992272f1d6f.png)
![image](https://user-images.githubusercontent.com/15194725/185909503-93c98eb1-bd3d-490a-a523-b4505c9155fb.png)

implicit func of plane 
![image](https://user-images.githubusercontent.com/15194725/185910195-e56c055e-14ec-4734-8329-81ff0e149b5a.png)
![image](https://user-images.githubusercontent.com/15194725/185910457-295f324e-023f-45ac-8729-3461cf7c5339.png)

exception d.n = 0 i.e plane normal is perpendicular to p
![image](https://user-images.githubusercontent.com/15194725/185910704-2d88e591-1b2e-411a-9d64-0d8ac86d6a72.png)

![image](https://user-images.githubusercontent.com/15194725/185910964-a794d090-8d25-494d-bc5e-5b4029d922d1.png)
![image](https://user-images.githubusercontent.com/15194725/185911042-e456576c-17fa-47c1-a4b3-88c314129875.png)

![image](https://user-images.githubusercontent.com/15194725/185911666-5cfa0e55-122f-4acc-b856-b7169286da32.png)

![image](https://user-images.githubusercontent.com/15194725/185912092-b0c40921-ba2e-4829-98d0-43325ff9ca9d.png)
![image](https://user-images.githubusercontent.com/15194725/185912918-bd9789ec-c7d1-43b0-81ad-5817f9edb651.png)

Ray Tracing Accelerators
![image](https://user-images.githubusercontent.com/15194725/185913260-c0ce1203-59d9-44f5-853b-76b4d3072882.png)
![image](https://user-images.githubusercontent.com/15194725/185913722-9332a9b2-7763-4961-a664-e3794b9d0a7c.png)
![image](https://user-images.githubusercontent.com/15194725/185918680-14848401-c80c-4dea-af35-b379d8f36a75.png)

GPU HW Ray Tracing 
![image](https://user-images.githubusercontent.com/15194725/185919299-e1268136-94ce-41d8-9665-e9ba066aa9ff.png)

GPU SW Ray Tracing 
The Quad covering entire screen will have a pixel as many times to be run by Rasterization Shader , where we can implement Ray Tracing logic
Vertex shader will have primary ray for us
![image](https://user-images.githubusercontent.com/15194725/185920056-ee050ba3-06af-42e3-8297-bd5d167cec48.png)


![image](https://user-images.githubusercontent.com/15194725/185920525-64a15378-cb72-43c7-b433-8a9c63358a38.png)

Intro to Graphics 20 - Shadows & Reflections, Ray Tracing

![image](https://user-images.githubusercontent.com/15194725/185922671-8e4fd4aa-a2d6-4680-bc4f-7b0504baa1ff.png)

![image](https://user-images.githubusercontent.com/15194725/185922952-3ccd600c-237f-4aac-9a84-1e6321f54be0.png)

![image](https://user-images.githubusercontent.com/15194725/185923263-b3b4bbc1-327d-4f2d-89dc-098588472ef2.png)

Using finit number of bits cannot exactly represent point on the plane
also all the math to calculate the point will bring FP error

So the secondary ray on that point is interscecting the surface itself from light source .
![image](https://user-images.githubusercontent.com/15194725/185924720-3d50bb9e-5980-44e2-8cb1-8d9718a44a1f.png)
![image](https://user-images.githubusercontent.com/15194725/185925000-7c2654c2-9787-4a6e-8e89-71481651713d.png)

![image](https://user-images.githubusercontent.com/15194725/185925348-38254576-0169-4973-bc9e-66528aa2fd53.png)
![image](https://user-images.githubusercontent.com/15194725/185925830-df05c863-3cf0-4085-b1cf-f822b5076aff.png)

![image](https://user-images.githubusercontent.com/15194725/185923370-7ce067e6-b44f-4f99-915c-10b22f618c62.png)

![image](https://user-images.githubusercontent.com/15194725/185936501-c02bfdde-dc5e-40d7-8154-92e980a448a7.png)

reflections:
![image](https://user-images.githubusercontent.com/15194725/185941969-12d97f32-7f68-4944-9db5-5e1c34e4bb5f.png)

![image](https://user-images.githubusercontent.com/15194725/185942412-b7801afd-2413-4c59-96dc-b3c5853ce2a7.png)

![image](https://user-images.githubusercontent.com/15194725/185942533-9f08ce66-6d2b-4781-9c7d-ed1aa3217c2a.png)
![image](https://user-images.githubusercontent.com/15194725/185942579-7d2f323e-7242-47b6-bd8c-f75a2298fe33.png)

![image](https://user-images.githubusercontent.com/15194725/186040874-926bbdb9-254e-4fa8-8188-018bfd5b171b.png)

![image](https://user-images.githubusercontent.com/15194725/186040903-f26565cc-f813-4315-b4ab-f40c4d3a11af.png)

Here Ks is same as Kr 
we assume specular exponent is infinity Cos(phi) will disappear 
![image](https://user-images.githubusercontent.com/15194725/186041160-27800419-e458-4e64-a4ad-f5a89aa9ddc8.png)

This can go on and on till inf  
So we put a MAX limit 
![image](https://user-images.githubusercontent.com/15194725/186042682-1182d41b-49d2-4829-b6fa-a4cd4fcf177e.png)

![image](https://user-images.githubusercontent.com/15194725/186058800-c0eec445-d1e2-4e4f-b3cf-f911aaa40285.png)

Ray Types:
![image](https://user-images.githubusercontent.com/15194725/186059604-6de1e3b6-ce13-4060-b43f-9a2afd003a3b.png)

Refraction: 
![image](https://user-images.githubusercontent.com/15194725/186058939-19fa3e0b-72d9-4ed3-803e-c724da106b1d.png)


Intro to Graphics 21 - Sampling
We must consider light Light sources AND from reflections as well  
![image](https://user-images.githubusercontent.com/15194725/186082345-19070b03-50b8-4d8c-aa72-fe8d5765e1ef.png)

So Equation changes to 
![image](https://user-images.githubusercontent.com/15194725/186082924-e1cab221-d6c4-42a9-a17a-2069b0ae5410.png)

Let diffuse term be black 
![image](https://user-images.githubusercontent.com/15194725/186082980-f071737e-26af-4460-b2dc-e2d0c4509867.png)
So if alhpha is inf this 
![image](https://user-images.githubusercontent.com/15194725/186083166-b163a82c-9225-4a90-8a04-1bbd928f4bd8.png)
Turns to 
![image](https://user-images.githubusercontent.com/15194725/186083309-17754f3a-50f2-472f-ba97-c07cddd3ed6f.png)

Only one direction matters , give up integral 

so with Simplification 
Also Ks = Kr 
![image](https://user-images.githubusercontent.com/15194725/186083495-f589e957-2a60-4000-aa7a-0d724c29b16f.png)
Above was Eq for 1979 


Mordern method is use Sampling :
![image](https://user-images.githubusercontent.com/15194725/186084084-7ce098fa-900a-4c4c-8bbc-512c386a8ead.png)
![image](https://user-images.githubusercontent.com/15194725/186084287-6ffd9dd9-81ad-4c11-a302-ddd46e0bdbbf.png)
![image](https://user-images.githubusercontent.com/15194725/186084527-09dd97ce-1a77-4427-ad36-abbb5b5f95d4.png)

![image](https://user-images.githubusercontent.com/15194725/186099669-4ca0ae1b-9087-4369-9ffa-0166920b8f6f.png)

This Above Avg Function might look good at first glance but is a terrible Idea 
![image](https://user-images.githubusercontent.com/15194725/186099920-59a6fd0e-705c-48f8-950a-87b48847259a.png)
![image](https://user-images.githubusercontent.com/15194725/186100069-508ea7d3-89e7-40a8-998f-bad6ba94fcb3.png)
![image](https://user-images.githubusercontent.com/15194725/186100178-23e94101-16f4-4670-92a4-3608032edcb2.png)

Only 9 diffrent shades but we have 64 points
![image](https://user-images.githubusercontent.com/15194725/186100293-9c02c963-044f-409a-950f-4f177750199e.png)
![image](https://user-images.githubusercontent.com/15194725/186100531-fa86e980-c2db-4e4e-b608-a5a6fa80c5d7.png)

There are lot of ways to gen random samples considerig material etc which is very large & complex topic. 
![image](https://user-images.githubusercontent.com/15194725/186100839-33e06a36-f9d3-4ccc-b59c-a0f0a272b696.png)

Softning the shadow edges 
![image](https://user-images.githubusercontent.com/15194725/186105051-7a7b7ccb-56a3-469f-900c-a53f204e09c1.png)

monte Carlo Simulation for indirect / reflected lights 
![image](https://user-images.githubusercontent.com/15194725/186105399-cf28a52f-4f19-443d-9dd9-4039fd3cc397.png)

Path Tracing can be thought as special case of Monte Carlo 
The idea is to trace the life Path 
![image](https://user-images.githubusercontent.com/15194725/186110493-5e4b7688-5901-4531-b735-29a73549e017.png)
![image](https://user-images.githubusercontent.com/15194725/186110808-4793a9a3-23c2-4ed3-af43-17413c9699c2.png)
![image](https://user-images.githubusercontent.com/15194725/186110908-49fb985d-cb9f-444b-9791-d27dfbab9cde.png)

Samples Per Pixel starting from 100 to 20000 
eventually image will converge 
![image](https://user-images.githubusercontent.com/15194725/186111201-dad0df98-1853-42c2-9f17-f55c099a9d65.png)
![image](https://user-images.githubusercontent.com/15194725/186111313-7e7344ad-2886-4ef5-a43f-35ae55bfc648.png)
![image](https://user-images.githubusercontent.com/15194725/186111378-0def3ded-d958-445c-8007-5619b917256d.png)
![image](https://user-images.githubusercontent.com/15194725/186111455-fe057471-647c-44e1-811a-458463d2bd7c.png)

with Denoising algo we do not have for path tracing to complete 
![image](https://user-images.githubusercontent.com/15194725/186111725-321bc6dd-3693-4977-9a5a-1543b45a91b9.png)


Intro to Graphics 22 - Signal Processing

If frequency is too high , samples may not be enough but thats ok because anyway we can barely hear them.
![image](https://user-images.githubusercontent.com/15194725/186115379-f70de6d4-ef1f-4418-809f-e0f992e72459.png)

low sampling rates will end up in reconstructing signal from a lower sampling rate of higher freq to a lower freq which didn't exist in original data

there is a freq which probably cannot be sampled high enough 
Aliasing : The misidentification of a signal frequency, introducing distortion or error.
"high-frequency sounds are prone to aliasing"

![image](https://user-images.githubusercontent.com/15194725/186131709-dab141e5-6eb0-4328-aaed-b5e6356d8990.png)

Pixel are not actually sqares they are samples 
![image](https://user-images.githubusercontent.com/15194725/186135144-21250a14-fa25-465f-8a20-49b9f36dcf8c.png)

Sharp Edges drops is super high freq in raster image 
![image](https://user-images.githubusercontent.com/15194725/186135979-a200d94e-f950-427b-b104-b32e69eeda09.png)

If we can smooth out edges then we wont have high freq issue
![image](https://user-images.githubusercontent.com/15194725/186136552-6e690029-afc8-4f0b-a473-d351e11b0316.png)
Aliasing in images
![image](https://user-images.githubusercontent.com/15194725/186136637-af304f6c-6038-436b-9a30-ea80a2ffb0a5.png)

![image](https://user-images.githubusercontent.com/15194725/186136817-34884fc8-cc90-4ffb-a5cb-83e1f589631f.png)

![image](https://user-images.githubusercontent.com/15194725/186137272-24eb0139-c08a-4d0f-8b07-69f640a43c0f.png)

![image](https://user-images.githubusercontent.com/15194725/186137568-3ee42c1c-0fca-4fd0-8b41-c1956aa23fe5.png)

![image](https://user-images.githubusercontent.com/15194725/186137791-b0640a7e-d20e-4eab-ac5e-f654454b997e.png)
![image](https://user-images.githubusercontent.com/15194725/186138026-da55c6fb-76d6-4f94-887b-b313411e6fe8.png)

Convolution is not multiplication

![image](https://user-images.githubusercontent.com/15194725/186138440-d7aabc21-1956-4256-9c44-683b869b87ff.png)
![image](https://user-images.githubusercontent.com/15194725/186138880-c09a4ca3-5cfd-463b-8989-d758998e3413.png)
![image](https://user-images.githubusercontent.com/15194725/186138979-28802c71-7160-4bce-ab38-45df7b521b60.png)
![image](https://user-images.githubusercontent.com/15194725/186139664-8a4f53c7-2916-410c-9c06-589d96692f20.png)

Intro to Graphics 23 - Computer Animation
![image](https://user-images.githubusercontent.com/15194725/186149667-afd32e74-d49f-4282-bd32-604aae1aa6e1.png)
![image](https://user-images.githubusercontent.com/15194725/186152020-55a104ba-df0a-4b0a-a3d7-0c41b2c8d2d9.png)
Encode / compress
![image](https://user-images.githubusercontent.com/15194725/186152494-8e720ced-fede-41df-8126-f7e491593588.png)
![image](https://user-images.githubusercontent.com/15194725/186152991-e2687c01-5f79-4db5-8c85-c1f37829cf40.png)

![image](https://user-images.githubusercontent.com/15194725/186153068-77f89538-b3a1-4a55-ae44-3c8eed3cb777.png)
![image](https://user-images.githubusercontent.com/15194725/186153594-f0531c78-4870-43f9-a881-e13d5f5860a2.png)
![image](https://user-images.githubusercontent.com/15194725/186153775-de04eee1-1fb2-471b-bd56-02dc84a22b5e.png)

Keyframing - Linear interpolation
![image](https://user-images.githubusercontent.com/15194725/186156747-ab98e701-c5c9-4fde-8de9-d4e37a0b7436.png)
![image](https://user-images.githubusercontent.com/15194725/186156894-5eaebea0-0d96-4b03-9bef-8e16ab3884da.png)
![image](https://user-images.githubusercontent.com/15194725/186157300-cf9cc642-b330-4a58-a05a-f117600d23c4.png)

![image](https://user-images.githubusercontent.com/15194725/186157446-448aba63-7c4f-457d-b088-6526871456be.png)
![image](https://user-images.githubusercontent.com/15194725/186157702-90a3bf4f-5fe6-4c66-8cf8-812a28b3152b.png)
![image](https://user-images.githubusercontent.com/15194725/186157800-771a7b4c-0752-42dc-8991-5f455f484f41.png)
![image](https://user-images.githubusercontent.com/15194725/186157995-1abde099-28cf-41ba-9fc6-a3db26610091.png)
![image](https://user-images.githubusercontent.com/15194725/186158081-8c680bde-95f1-4a9b-bc7a-fc4e2936da44.png)
![image](https://user-images.githubusercontent.com/15194725/186158377-03f0cdb0-4fef-4457-b08b-1125cf02bf4f.png)
![image](https://user-images.githubusercontent.com/15194725/186161301-21f4aa1f-c971-4c90-a08d-a450bdd0031e.png)
![image](https://user-images.githubusercontent.com/15194725/186161363-60c2940c-bfa8-4d9e-94e9-dc06ee57cb19.png)
![image](https://user-images.githubusercontent.com/15194725/186161546-9da4ec1f-87b5-4c15-96db-39ef5fa0bb66.png)
![image](https://user-images.githubusercontent.com/15194725/186161851-2e120f5b-df91-4e66-a13d-c3756d4bcf20.png)
![image](https://user-images.githubusercontent.com/15194725/186167688-e10beb6a-4dc1-43fa-9d63-b846c3e08b78.png)
Transferring motion and facial expression to Ape 
![image](https://user-images.githubusercontent.com/15194725/186167778-19c934b4-3da6-495b-8375-6827d795cdb3.png)

Intro to Graphics 24 - Physics Based Animation

![image](https://user-images.githubusercontent.com/15194725/186199521-918fee53-307c-459c-955a-57c1b5279e10.png)
![image](https://user-images.githubusercontent.com/15194725/186199701-ace40276-65ff-4cb6-9316-8326e51ef260.png)
![image](https://user-images.githubusercontent.com/15194725/186200045-50dfa3e9-575c-482c-abd7-a9d89baaa01a.png)
![image](https://user-images.githubusercontent.com/15194725/186200281-89de0aad-3523-482f-b44f-4311179ab192.png)
![image](https://user-images.githubusercontent.com/15194725/186200540-34f5c0f2-b249-4abf-996b-c8ed8876ed7b.png)
![image](https://user-images.githubusercontent.com/15194725/186200822-efbf334f-4304-40a1-856f-708021dd89a1.png)

Explicit Eulers integration - adds energy to system 
![image](https://user-images.githubusercontent.com/15194725/186259960-c1ece92d-04a4-4e69-84b1-aa0eb61b55e6.png)

Implicit Eulers integration  - removes energy from system slows down
issue here is to be able to calculate force at the end of the time stamp , 
cannot compute force at end of timestamp using state at beginning of timestamp 
so its circular , to able to compute state we need to know force, to be able to know force we need to know state .
![image](https://user-images.githubusercontent.com/15194725/186260352-77f1a792-5b1a-4bdf-bdde-e418b6b62c6e.png)

Something which is easier than implicit
![image](https://user-images.githubusercontent.com/15194725/186261276-502ce323-b68c-4b8b-b012-fce145af5e63.png)

![image](https://user-images.githubusercontent.com/15194725/186261412-5d7bbec7-ae4b-4fb5-b8b9-7f51c0f45f46.png)

Spring force 
![image](https://user-images.githubusercontent.com/15194725/186261682-2afc31da-2ce0-4cae-beaf-1e91170c1d64.png)
![image](https://user-images.githubusercontent.com/15194725/186262045-b5d29da3-004e-4b09-b259-d7d2b2d41006.png)

Mass Spring system can be used in cloth , wall
![image](https://user-images.githubusercontent.com/15194725/186262316-06e60ac9-c151-4ccb-89db-0c10e6597d52.png)

![image](https://user-images.githubusercontent.com/15194725/186262823-9eeb5e32-fd4b-4ea0-875e-5b7d94da16d7.png)

![image](https://user-images.githubusercontent.com/15194725/186265171-b9fcf363-57ee-4139-b090-b9c87c90c159.png)

![image](https://user-images.githubusercontent.com/15194725/186265251-770ebbb3-742e-4dc2-9f13-a3433fb8f076.png)
![image](https://user-images.githubusercontent.com/15194725/186265421-a99a9a2b-b4e9-401c-a28f-4aa20ca945c9.png)
![image](https://user-images.githubusercontent.com/15194725/186265484-3d49b814-fbd6-4536-b91a-c13b3ae47e18.png)
![image](https://user-images.githubusercontent.com/15194725/186266235-ca4bd2ed-5f80-4716-a391-43438713dfab.png)

![image](https://user-images.githubusercontent.com/15194725/186266733-d62d5cce-c720-4e89-b7ad-bd2f07e45b1c.png)
![image](https://user-images.githubusercontent.com/15194725/186289499-758e9864-cb52-47bb-acf9-55ac2027acf6.png)
![image](https://user-images.githubusercontent.com/15194725/186289576-92536287-b20e-4d06-b965-e1bdb18ccc5c.png)
![image](https://user-images.githubusercontent.com/15194725/186290637-e533f65d-8db4-43ff-880a-e6783c576845.png)
![image](https://user-images.githubusercontent.com/15194725/186290685-6622d40c-a188-41e6-80a8-c36cdb8d14da.png)
![image](https://user-images.githubusercontent.com/15194725/186290746-c1115096-c887-4b8e-ae0c-3b21b97fa9f4.png)
![image](https://user-images.githubusercontent.com/15194725/186290871-1b3d9628-cd50-40b6-9382-68a105150afd.png)

Collision:
Collision Detection
Collision handling
![image](https://user-images.githubusercontent.com/15194725/186295195-9bace262-a401-4315-bbd2-67111902ecc0.png)
![image](https://user-images.githubusercontent.com/15194725/186297424-ee25d3b3-9242-4a64-aa49-c7535ebeead3.png)
![image](https://user-images.githubusercontent.com/15194725/186297503-9d6bbd9a-c784-482f-8ae5-9a5750b67eca.png)
![image](https://user-images.githubusercontent.com/15194725/186297549-9f886a86-16f0-4c4b-8b03-5e3381659a1b.png)

Intro to Graphics 25 - Simulation in Graphics

6 DOF = 3 position , 3 rotation
![image](https://user-images.githubusercontent.com/15194725/186299080-2d82ff2a-7e46-4985-8be3-68f185218cac.png)
Rest in contact to avoid wasteful computations
Stacking if collided with another body rest in contact
![image](https://user-images.githubusercontent.com/15194725/186300961-6f832d06-c892-4199-8a8d-356d886b2567.png)
![image](https://user-images.githubusercontent.com/15194725/186301122-ff783ead-8e03-48a8-b555-e1f269e6913f.png)

Joined bodies 
![image](https://user-images.githubusercontent.com/15194725/186301385-bfd815b4-88bd-491e-8fa8-347e667da784.png)
![image](https://user-images.githubusercontent.com/15194725/186301433-d933e76e-e4b7-48b7-9644-6ec27b90161d.png)
![image](https://user-images.githubusercontent.com/15194725/186304391-7557c807-46d9-4f20-9396-89c18661ece9.png)
![image](https://user-images.githubusercontent.com/15194725/186304495-0535a337-a19b-4a08-8ceb-a41c97da6a59.png)
![image](https://user-images.githubusercontent.com/15194725/186304767-691ffe09-a214-44de-a1ef-bdb3cb4ee58f.png)
![image](https://user-images.githubusercontent.com/15194725/186304890-f12003da-d635-4369-b093-2deeaf108808.png)
![image](https://user-images.githubusercontent.com/15194725/186305572-b2671ca5-b96b-4787-b48c-5175398335a0.png)
![image](https://user-images.githubusercontent.com/15194725/186306112-6273abf6-352a-4cf0-8cca-bf574d689dab.png)
![image](https://user-images.githubusercontent.com/15194725/186309949-e5088961-cd21-4474-a161-864bbf00c7e3.png)

Hard and cannot be used for water as water is practically not compressible.
![image](https://user-images.githubusercontent.com/15194725/186310171-0c6b9120-a7df-42ba-ad9d-d94131693bbf.png)

Grid based fluid simulations or Eulirian Fluid Simulation and gas , explosions 
![image](https://user-images.githubusercontent.com/15194725/186310699-a3f5af10-cb07-4342-a858-c9fb8189db86.png)
![image](https://user-images.githubusercontent.com/15194725/186311526-2e1f304c-284c-4596-a664-7512989c67dd.png)

Hybrid combine strenths of Eulerian and lagrangian fluid simulations , Grid based and particle based
Grid based solves pressure nicely make sure that velocity field it generates is divergent free.so fluid id not suppose to compress 
Velocity field may or may not be divergence free
![image](https://user-images.githubusercontent.com/15194725/186324445-779dae4b-2d97-4279-ab61-113d42d247e5.png)
![image](https://user-images.githubusercontent.com/15194725/186324964-a2c36f50-d8da-4a25-9213-f161ac31a6e2.png)

![image](https://user-images.githubusercontent.com/15194725/186325458-274b552f-5400-4517-99dc-2d739dc65598.png)

![image](https://user-images.githubusercontent.com/15194725/186325652-b6407328-c610-4a85-a0e9-293cf727b3c2.png)

Played video from. 
![image](https://user-images.githubusercontent.com/15194725/186325873-b95fe2f6-5ac9-45f8-8d9e-e17b0e664de3.png)

