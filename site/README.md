# Qiskit Lab project website

An English project website inspired by the public DAM landing page. The opening
section pairs lightweight typography and an outlined action with an abstract
illustration inspired by entanglement. It does not embed DAM, use its sign-in flow,
or require an account to explore the site.
The palette, surface, spacing, radii, and focus tokens live in `styles.css`, and the
playground uses the same palette for its diagrams and charts. The site uses static
HTML, CSS, and JavaScript, with no build step or runtime dependencies.
The DAM and Qiskit logos were supplied by the repository owner. They appear as
“Built on DAM” and “Built with Qiskit” technology credits in the footer.
The project uses its own text wordmark and a favicon inspired by the entanglement
artwork. The PNG version also serves as the Apple touch icon.
The header repository link uses the GitHub mark from Primer Octicons.
IBM Plex fonts are self-hosted; their license is in `assets/PLEX-LICENSE.txt`.
The Latin IBM Plex Sans Light font comes from `@ibm/plex` version `6.4.0`.

Preview from the repository root:

```sh
python3 -m http.server 4173 --directory site --bind 127.0.0.1
```

Open <http://127.0.0.1:4173>. The `Publish project website` GitHub Actions
workflow deploys this directory to <https://brun3y.github.io/qiskit_lab/> when
website changes reach `main`. GitHub Pages must use the GitHub Actions source.
Deployment adds content versions to the stylesheet and script URLs so browsers
load the matching assets after an update.

Link previews use the Open Graph tags in `index.html` and the 1200 × 630 PNG
at `assets/qiskit-lab-preview.png`. Keep the preview image URL absolute and the
declared dimensions and alt text in sync with the image.

The DAM setup instructions follow the catalog workflow: **Starter kits → Research
→ Qiskit Lab → Use this starter kit**. The owner-supplied animated walkthrough
appears beneath the instructions. Its pause control and reduced-motion
preferences use a still frame.

The playground illustrates fixed, ideal Bell, GHZ, and two-qubit Grover circuits.
It uses analytically specified probabilities and `Math.random()` to draw 1,024
browser samples. It does not execute Qiskit or submit QPU jobs. These illustrations
are not scientific receipts or hardware results. The Grover diagram groups its
phase oracle and diffusion operator into logical blocks.

The page includes keyboard-accessible tabs, native FAQ disclosures, a mobile
navigation menu, and clipboard actions.
Operating-system reduced-motion preferences disable animated effects.
