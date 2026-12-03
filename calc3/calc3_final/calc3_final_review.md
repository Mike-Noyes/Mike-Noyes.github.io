# These are some review problems that will help you prepare for the Calc 3 final exam.

If you click on **Solution** a worked solution will appear. Only do this after you have attempted the question yourself.

New material: Green’s Theorem through the Divergence Theorem. These are original practice questions, not predictions of the final.

## Green’s Theorem

* **1.** Compute $\oint_C (y^2\,dx+3x\,dy)$ for the counterclockwise boundary of $0\le x\le2,\ 0\le y\le1$.

  <details>
  <summary><strong>Solution</strong></summary>

  Identify $P=y^2$ and $Q=3x$. Since $C$ is closed and counterclockwise and the field is smooth everywhere, Green's Theorem applies.

  $$Q_x=3,\qquad P_y=2y.$$

  The rectangular region has bounds $0\le x\le2$ and $0\le y\le1$. Therefore

  $$\oint_C P\,dx+Q\,dy=\iint_D(Q_x-P_y)\,dA=\int_0^2\int_0^1(3-2y)\,dy\,dx.$$

  Integrate with respect to $y$ first:

  $$\int_0^2[3y-y^2]_0^1\,dx=\int_0^2 2\,dx=[2x]_0^2=\boxed{4}.$$

  </details>

* **2.** Compute $\oint_C -2y\,dx+2x\,dy$ around the circle of radius 3, clockwise.

  <details>
  <summary><strong>Solution</strong></summary>

  Here $P=-2y$ and $Q=2x$, so

  $$Q_x=2,\qquad P_y=-2,\qquad Q_x-P_y=4.$$

  Green's Theorem assumes counterclockwise orientation. Our curve is clockwise, so we must negate the result. The interior is the disk $0\le r\le3$, $0\le\theta\le2\pi$.

  $$\oint_C P\,dx+Q\,dy=-\int_0^{2\pi}\int_0^3 4r\,dr\,d\theta$$

  $$=-\int_0^{2\pi}[2r^2]_0^3\,d\theta=-18[\theta]_0^{2\pi}=\boxed{-36\pi}.$$

  Alternatively, the scalar curl is constant, so the answer is minus four times the disk area.

  </details>

* **3.** Find the outward planar flux of $\vec F=\langle x^2,y\rangle$ across the triangle with vertices $(0,0),(2,0),(0,2)$.

  <details>
  <summary><strong>Solution</strong></summary>

  For outward flux, use the flux form of Green's Theorem, not the circulation form. With $P=x^2$ and $Q=y$,

  $$P_x=2x,\qquad Q_y=1.$$

  The sloping side of the triangle is $x+y=2$. A vertical slice starts at $y=0$ and ends at $y=2-x$, with $0\le x\le2$.

  $$\oint_C\vec F\cdot\vec n\,ds=\iint_D(P_x+Q_y)\,dA=\int_0^2\int_0^{2-x}(2x+1)\,dy\,dx$$

  $$=\int_0^2(2x+1)(2-x)\,dx=\int_0^2(-2x^2+3x+2)\,dx$$

  $$=\left[-\frac{2x^3}{3}+\frac{3x^2}{2}+2x\right]_0^2=\boxed{14/3}.$$

  </details>

## Curl and divergence

* **4.** For $\vec F=\langle yz,xz^2,xy\rangle$, find curl and divergence.

  <details>
  <summary><strong>Solution</strong></summary>

  Write $P=yz$, $Q=xz^2$, and $R=xy$. The curl formula is

  $$\nabla\times\vec F=\langle R_y-Q_z,P_z-R_x,Q_x-P_y\rangle.$$

  Compute the six partial derivatives:

  $$R_y=x,\quad Q_z=2xz,\quad P_z=y,\quad R_x=y,\quad Q_x=z^2,\quad P_y=z.$$

  Substitute:

  $$\boxed{\nabla\times\vec F=\langle x-2xz,0,z^2-z\rangle}.$$

  For divergence, differentiate each component with respect to its corresponding variable:

  $$P_x=0,\qquad Q_y=0,\qquad R_z=0.$$

  $$\boxed{\nabla\cdot\vec F=0}.$$

  </details>

* **5.** For $\vec F=\langle 2x-y,x+2y,0\rangle$, describe local expansion and rotation.

  <details>
  <summary><strong>Solution</strong></summary>

  Let $P=2x-y$, $Q=x+2y$, $R=0$. Then

  $$P_x=2,\quad Q_y=2,\quad R_z=0,$$

  $$\nabla\cdot\vec F=2+2+0=4.$$

  Positive divergence means positive net outward flux per unit volume (local expansion). For curl,

  $$R_y=Q_z=P_z=R_x=0,\qquad Q_x=1,\quad P_y=-1.$$

  $$\nabla\times\vec F=\langle0,0,1-(-1)\rangle=\langle0,0,2\rangle.$$

  By the right-hand rule, positive $z$ curl corresponds to counterclockwise local rotation when viewed from the positive $z$-axis. The field combines expansion and rotation.

  </details>

* **6.** Can $\vec G=\langle x,y,z\rangle$ be the curl of a $C^2$ vector field on an open ball?

  <details>
  <summary><strong>Solution</strong></summary>

  If $\vec G=\nabla\times\vec F$ for a $C^2$ field, then equality of mixed partial derivatives implies

  $$\nabla\cdot(\nabla\times\vec F)=0.$$

  Indeed, for $\vec F=\langle P,Q,R\rangle$ the expression is

  $$(R_{yx}-Q_{zx})+(P_{zy}-R_{xy})+(Q_{xz}-P_{yz})=0.$$

  But for the proposed field,

  $$\nabla\cdot\vec G=\frac{\partial x}{\partial x}+\frac{\partial y}{\partial y}+\frac{\partial z}{\partial z}=3.$$

  This contradicts the necessary identity, so the answer is no.

  </details>

## Scalar surface integrals

* **7.** Find the area of $z=x^2+y^2$ below $z=1$.

  <details>
  <summary><strong>Solution</strong></summary>

  The surface is a graph $z=g(x,y)=x^2+y^2$. Its intersection with $z=1$ is $x^2+y^2=1$, so its projection is the unit disk.

  Parameterize by $\vec r(x,y)=\langle x,y,x^2+y^2\rangle$. Then

  $$\vec r_x=\langle1,0,2x\rangle,\qquad\vec r_y=\langle0,1,2y\rangle,$$

  $$\vec r_x\times\vec r_y=\langle-2x,-2y,1\rangle,$$

  $$|\vec r_x\times\vec r_y|=\sqrt{1+4x^2+4y^2}.$$

  Now change the Cartesian double integral to polar coordinates. This is where the factor $r$ enters:

  $$A=\iint_D\sqrt{1+4x^2+4y^2}\,dA=\int_0^{2\pi}\int_0^1\sqrt{1+4r^2}\,r\,dr\,d\theta.$$

  Let $w=1+4r^2$, so $dw=8r\,dr$. The radial bounds become 1 and 5.

  $$A=\frac{2\pi}{8}\int_1^5 w^{1/2}\,dw=\frac{\pi}{4}\left[\frac23w^{3/2}\right]_1^5=\boxed{\frac{\pi}{6}(5^{3/2}-1)}.$$

  </details>

* **8.** Evaluate $\iint_S z\,dS$ on the lateral cylinder $x^2+y^2=9$, $0\le z\le2$.

  <details>
  <summary><strong>Solution</strong></summary>

  The radius is fixed at 3. Use angle and height as the two parameters:

  $$\vec r(\theta,z)=\langle3\cos\theta,3\sin\theta,z\rangle,\quad 0\le\theta\le2\pi,\quad0\le z\le2.$$

  $$\vec r_\theta=\langle-3\sin\theta,3\cos\theta,0\rangle,\qquad\vec r_z=\langle0,0,1\rangle.$$

  $$\vec r_\theta\times\vec r_z=\langle3\cos\theta,3\sin\theta,0\rangle,$$

  $$|\vec r_\theta\times\vec r_z|=\sqrt{9\cos^2\theta+9\sin^2\theta}=3.$$

  The scalar integrand evaluated on the surface is simply $z$. Thus

  $$\iint_S z\,dS=\int_0^{2\pi}\int_0^2 3z\,dz\,d\theta=\int_0^{2\pi}\left[\frac32z^2\right]_0^2d\theta=\boxed{12\pi}.$$

  Do not insert another radial factor: the cross product already measures surface stretching.

  </details>

* **9.** Set up the area integral for $\vec r(u,v)=\langle u,v^2,uv\rangle$, $1\le u\le2,1\le v\le3$.

  <details>
  <summary><strong>Solution</strong></summary>

  For a parameterized surface, $A=\iint_D|\vec r_u\times\vec r_v|\,du\,dv$. Differentiate component by component:

  $$\vec r_u=\langle1,0,v\rangle,\qquad\vec r_v=\langle0,2v,u\rangle.$$

  Compute the cross product:

  $$\vec r_u\times\vec r_v=\langle0u-v(2v),v(0)-1u,1(2v)-0(0)\rangle$$

  $$=\langle-2v^2,-u,2v\rangle.$$

  Its magnitude is $\sqrt{4v^4+u^2+4v^2}$. The parameter domain is the given rectangle, so

  $$\boxed{A=\int_1^2\int_1^3\sqrt{4v^4+u^2+4v^2}\,dv\,du}.$$

  The problem asks only for setup, not evaluation.

  </details>

## Flux integrals

* **10.** Find upward flux of $\vec F=\langle x,y,2\rangle$ through $z=3-x-y$ over $x,y\ge0,x+y\le3$.

  <details>
  <summary><strong>Solution</strong></summary>

  Use the graph parameterization $\vec r(x,y)=\langle x,y,3-x-y\rangle$. Then

  $$\vec r_x=\langle1,0,-1\rangle,\qquad\vec r_y=\langle0,1,-1\rangle,$$

  $$\vec r_x\times\vec r_y=\langle1,1,1\rangle.$$

  The positive third component gives the required upward orientation. Evaluate the field on the surface and take the dot product:

  $$\vec F(\vec r(x,y))=\langle x,y,2\rangle,$$

  $$\vec F(\vec r)\cdot(\vec r_x\times\vec r_y)=x+y+2.$$

  The triangular projection has $0\le x\le3$, $0\le y\le3-x$. Hence

  $$\iint_S\vec F\cdot d\vec S=\int_0^3\int_0^{3-x}(x+y+2)\,dy\,dx$$

  $$=\int_0^3\left[(x+2)y+\frac{y^2}{2}\right]_0^{3-x}dx$$

  $$=\int_0^3\left(\frac{21}{2}-2x-\frac{x^2}{2}\right)dx=\left[\frac{21x}{2}-x^2-\frac{x^3}{6}\right]_0^3=\boxed{18}.$$

  </details>

* **11.** Find outward flux of $\vec F=\langle x,y,0\rangle$ through the lateral cylinder $x^2+y^2=4$, $0\le z\le5$.

  <details>
  <summary><strong>Solution</strong></summary>

  Take the cylinder to extend from $z=0$ to $z=5$ (the answer is independent of its vertical position).

  $$\vec r(\theta,z)=\langle2\cos\theta,2\sin\theta,z\rangle.$$

  $$\vec r_\theta=\langle-2\sin\theta,2\cos\theta,0\rangle,\qquad\vec r_z=\langle0,0,1\rangle.$$

  $$\vec r_\theta\times\vec r_z=\langle2\cos\theta,2\sin\theta,0\rangle.$$

  This points radially outward. Substituting into the field gives $\vec F(\vec r)=\langle2\cos\theta,2\sin\theta,0\rangle$. Therefore

  $$\vec F(\vec r)\cdot(\vec r_\theta\times\vec r_z)=4\cos^2\theta+4\sin^2\theta=4.$$

  $$\iint_S\vec F\cdot d\vec S=\int_0^{2\pi}\int_0^5 4\,dz\,d\theta=\int_0^{2\pi}20\,d\theta=\boxed{40\pi}.$$

  </details>

* **12.** What is the flux of $\vec F=\langle-y,x,0\rangle$ through any sphere centered at the origin?

  <details>
  <summary><strong>Solution</strong></summary>

  Let the sphere have radius $R>0$. At any point on it, the outward unit normal is

  $$\vec n=\frac{\langle x,y,z\rangle}{R},\qquad R=\sqrt{x^2+y^2+z^2}.$$

  Compute the dot product:

  $$\vec F\cdot\vec n=\frac{-yx+xy+0z}{R}=0.$$

  The field is tangent to the sphere everywhere (or zero), so no flow crosses it.

  $$\iint_S\vec F\cdot d\vec S=\iint_S0\,dS=\boxed{0}.$$

  Reversing the orientation also gives zero.

  </details>

## Stokes’ Theorem

* **13.** Use Stokes to compute circulation of $\vec F=\langle-z,2x,y\rangle$ around the circle $x^2+y^2=4,z=3$, counterclockwise viewed from above.

  <details>
  <summary><strong>Solution</strong></summary>

  Stokes' Theorem allows us to replace the circulation with the flux of curl through a surface with the same oriented boundary. Choose the flat disk $z=3$, $x^2+y^2\le4$ with upward orientation, consistent with counterclockwise traversal viewed from above.

  For $P=-z$, $Q=2x$, $R=y$,

  $$R_y=1,\ Q_z=0,\ P_z=-1,\ R_x=0,\ Q_x=2,\ P_y=0.$$

  $$\nabla\times\vec F=\langle1,-1,2\rangle.$$

  Parameterize the disk by $\vec r(x,y)=\langle x,y,3\rangle$. Its partial derivatives are $\vec r_x=\langle1,0,0\rangle$ and $\vec r_y=\langle0,1,0\rangle$, so their cross product is $\langle0,0,1\rangle$.

  $$\oint_C\vec F\cdot d\vec r=\iint_D\langle1,-1,2\rangle\cdot\langle0,0,1\rangle\,dA$$

  $$=\int_0^{2\pi}\int_0^2 2r\,dr\,d\theta=\int_0^{2\pi}4\,d\theta=\boxed{8\pi}.$$

  </details>

* **14.** Find circulation of $\vec F=\langle0,0,y\rangle$ around the boundary of $z=2x$ over the unit disk, oriented by the upward normal.

  <details>
  <summary><strong>Solution</strong></summary>

  Here $P=Q=0$, $R=y$. Thus $R_y=1$ and all other partial derivatives in the curl formula are zero:

  $$\nabla\times\vec F=\langle1,0,0\rangle.$$

  Use the surface $\vec r(x,y)=\langle x,y,2x\rangle$ over the unit disk. Compute

  $$\vec r_x=\langle1,0,2\rangle,\qquad\vec r_y=\langle0,1,0\rangle,$$

  $$\vec r_x\times\vec r_y=\langle-2,0,1\rangle.$$

  The third component is positive, so this agrees with the specified upward orientation. Stokes' Theorem gives

  $$\oint_C\vec F\cdot d\vec r=\iint_D\langle1,0,0\rangle\cdot\langle-2,0,1\rangle\,dA$$

  $$=\int_0^{2\pi}\int_0^1-2r\,dr\,d\theta=\int_0^{2\pi}[-r^2]_0^1\,d\theta=\boxed{-2\pi}.$$

  </details>

* **15.** What is $\iint_S(\nabla\times\vec F)\cdot d\vec S$ on a closed sphere if $\vec F$ is $C^2$ on a neighborhood of the ball?

  <details>
  <summary><strong>Solution</strong></summary>

  Let $E$ be the ball enclosed by $S$. Since $\vec F$ is $C^2$ on a neighborhood of $E$, its curl is continuously differentiable there. The Divergence Theorem applied to $\nabla\times\vec F$ gives (for outward orientation)

  $$\iint_S(\nabla\times\vec F)\cdot d\vec S=\iiint_E\nabla\cdot(\nabla\times\vec F)\,dV.$$

  Equality of mixed partial derivatives gives $\nabla\cdot(\nabla\times\vec F)=0$ (see Problem 6). Therefore the integral is $\boxed{0}$.

  Alternatively, Stokes' Theorem gives zero because a closed sphere has no boundary curve. Inward orientation also yields zero.

  </details>

## Divergence Theorem (Gauss)

* **16.** Find outward flux of $\vec F=\langle x^3,y^3,z^3\rangle$ through the unit sphere.

  <details>
  <summary><strong>Solution</strong></summary>

  The sphere is closed and outward oriented, and the field is smooth everywhere. Use the Divergence Theorem:

  $$\nabla\cdot\vec F=3x^2+3y^2+3z^2=3\rho^2.$$

  The solid is the unit ball: $0\le\rho\le1$, $0\le\phi\le\pi$, $0\le\theta\le2\pi$. Since $dV=\rho^2\sin\phi\,d\rho\,d\phi\,d\theta$,

  $$\iint_S\vec F\cdot d\vec S=\int_0^{2\pi}\int_0^\pi\int_0^1 3\rho^4\sin\phi\,d\rho\,d\phi\,d\theta$$

  $$=\int_0^{2\pi}\int_0^\pi\frac35\sin\phi\,d\phi\,d\theta$$

  $$=\int_0^{2\pi}\frac35[-\cos\phi]_0^\pi\,d\theta=\frac65(2\pi)=\boxed{12\pi/5}.$$

  </details>

* **17.** Find outward flux of $\vec F=\langle x,y,z+2\rangle$ through the upper hemisphere of radius 2, excluding the base.

  <details>
  <summary><strong>Solution</strong></summary>

  The hemisphere alone is not closed. Add the disk $B$ at $z=0$, $x^2+y^2\le4$, to enclose the upper half-ball $E$. The outward normal on the disk points downward.

  $$\nabla\cdot\vec F=\frac{\partial x}{\partial x}+\frac{\partial y}{\partial y}+\frac{\partial(z+2)}{\partial z}=3.$$

  Using spherical coordinates, the closed flux is

  $$\Phi_{S}+\Phi_B=\int_0^{2\pi}\int_0^{\pi/2}\int_0^2 3\rho^2\sin\phi\,d\rho\,d\phi\,d\theta$$

  $$=\int_0^{2\pi}\int_0^{\pi/2}8\sin\phi\,d\phi\,d\theta=16\pi.$$

  On the base, $\vec F(x,y,0)=\langle x,y,2\rangle$ and $\vec n=\langle0,0,-1\rangle$, so $\vec F\cdot\vec n=-2$. Thus

  $$\Phi_B=\int_0^{2\pi}\int_0^2-2r\,dr\,d\theta=-8\pi.$$

  Subtract the base flux from the closed flux:

  $$\Phi_S=16\pi-(-8\pi)=\boxed{24\pi}.$$

  </details>

* **18.** Find outward flux of $\vec F=\langle 2x,3y,4z\rangle$ through the boundary of $[0,1]\times[0,2]\times[0,3]$.

  <details>
  <summary><strong>Solution</strong></summary>

  The boundary of the box consists of six faces and is closed. Rather than compute six separate surface integrals, use the Divergence Theorem.

  $$\nabla\cdot\vec F=\frac{\partial(2x)}{\partial x}+\frac{\partial(3y)}{\partial y}+\frac{\partial(4z)}{\partial z}=2+3+4=9.$$

  The box has constant bounds, so

  $$\iint_{\partial E}\vec F\cdot d\vec S=\int_0^1\int_0^2\int_0^3 9\,dz\,dy\,dx$$

  $$=\int_0^1\int_0^2[9z]_0^3\,dy\,dx=\int_0^1[27y]_0^2\,dx$$

  $$=\int_0^1 54\,dx=\boxed{54}.$$

  Equivalently, constant divergence times volume gives $9(1\cdot2\cdot3)=54$.

  </details>

## Navigation

* [Back to the Calc 3 Final Page](calc3_final.html)
* [Back to the Calc 3 Main Page](../../calc3.html)
* [Back to Home](../../index.html)



