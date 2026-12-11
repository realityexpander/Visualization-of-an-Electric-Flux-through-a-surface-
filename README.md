# Electric Flux in 3D

Rotate a flat surface in a uniform electric field and see how the field angle changes the normal component and signed electric flux. The app uses a single HTML file with embedded CSS, JavaScript, and SVG. It runs offline in a modern browser.

<img width="1013" height="740" alt="image" src="https://github.com/user-attachments/assets/0c46c10b-4429-4810-addb-dba2285c4772" />

Link to live app: https://realityexpander.github.io/Visualization-of-an-Electric-Flux-through-a-surface-/

Conversation with ChatGPT:
https://chatgpt.com/g/g-p-6ad52a03ce348191a6ad6c228049dee0-ece-101-stuff/c/6b1c12b5-c9e0-83e9-bb66-c8cc2389a30d

## Run locally

Download [`index.html`](index.html) and open it in your browser. No installation, build, or local server is required.

## Controls

- **Rotate the view** by dragging the diagram with a mouse or finger. The arrow buttons provide the same camera controls by keyboard. **Reset view** restores the starting camera angle.
- **Change the field angle** with the slider or select **0°**, **90°**, or **180°**. The angle is measured from the chosen surface normal to the electric field.
- **Read the diagram** using the blue electric field arrows, the dashed surface normal, and the gold normal component. The highlighted tile represents the area element `dS`.

Rotating the camera leaves the physical angle and flux unchanged.

## Physics

The oriented area element is $d\mathbf{S}=\hat{\mathbf{n}}\,dS$, where $dS$ is a scalar area and $\hat{\mathbf{n}}$ is the chosen unit normal. The dot product gives the component of the field along that normal.

$$
\Phi_E=\iint_S \mathbf{E}\cdot d\mathbf{S}
      =\iint_S E\cos(\theta)\,dS
$$

The app models an open, flat surface with area $A=6\,\mathrm{m}^2$ in a uniform field of magnitude $E=10\,\mathrm{N/C}$. The normal field is constant across the surface, so the integral simplifies to $\Phi_E=EA\cos(\theta)$.

| Angle | Normal field (N/C) | Electric flux (N·m²/C) |
| --- | ---: | ---: |
| 0° | +10.00 | +60.00 |
| 90° | 0.00 | 0.00 |
| 180° | −10.00 | −60.00 |

At 90°, the field is tangent to the surface. Beyond 90°, the normal component changes sign because the field crosses the surface opposite the chosen normal. For a curved surface or a nonuniform field, evaluate the surface integral with the local normal and local field at each point.

## Repository layout

- [`index.html`](index.html) contains the interface, the 3D-to-2D orthographic projection, and the flux calculation.
- [`README.md`](README.md) documents how to run and use the app.

The app can also be served from a static host such as GitHub Pages. Use the repository root containing `index.html` as the publishing directory.
