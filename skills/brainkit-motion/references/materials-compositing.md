# Material and compositing

Write three observable properties for the intended surface. A useful paper brief: warm fibers on the sheet plane, a clean crease that darkens under bend, and diffuse light with a short contact shadow. The same sheet needs consistent grain scale, lighting, edge behavior, and weight throughout a shot. Let camera distance and delivery size decide which properties can read.

## Build in passes

1. **Silhouette and depth.** Make an untextured frame with three distinct planes. Use overlap, scale, perspective and value to support the focal subject. Keep shadows anchored to contact and depth. Check the minimum contrast a moving subject sees across the entire shot.
2. **Local surface.** Attach fiber, scuffs, dots or brushstroke to the surface's own coordinates. If it transforms, its marks travel with it. Reserve screen-space grain for an explicitly camera/image-wide finish. Compare coarse material variation, mid-scale wear, and fine grain in separate passes. Inspect fine pattern after delivery downsampling and compression.
3. **Light and atmosphere.** Choose source direction, softness, and falloff. Use rim light to separate only the edges the scene needs. In a collage, paper planes can have different reflectance while sharing light direction and tabletop shadow. In live-action composites, match black level, depth, edge sharpness, light color, grain, lens blur and motion blur to the receiving plate.
4. **Edge and alpha.** Keep the matte attached to the image or object whose edge it defines. Check on light and dark test grounds and look for halos. Confirm whether source and tool expect straight or premultiplied alpha. For scene-referred footage or 3D, manage blend, exposure and light operations in the correct working space and compare after the target display transform.
5. **Finish with intention.** Add regional bloom or light spill when the source actually emits or scatters light. Check chroma clipping and losing detail under tone mapping. If a smear, glass effect, or temporal filter flickers after export, isolate it by toggling one pass at a time, then use a coherent alternative.

## Translate the same art direction across tools

| Want | 2D layer renderer | 3D renderer |
|---|---|---|
| Paper folds | Place the same grain patch inside each face mask. Define shadow under a hinged face. | Set material coordinates and roughness, then direct a soft key and contact shadow. |
| Hand-drawn line | Use a small set of intentional redraws or line-shape poses at selected exposures. | Keep textures on the surface. Use held frames, line variation, and a stable camera to retain drawing character. |
| Halftone depth | Attach dots to a shadow/value pass. Control size at export scale. | Use surface or lighting coordinates to place dots. Test moiré at target sampling and motion. |
| Refraction | Layer a modest displacement with a restrained edge highlight on a stable, legible backdrop. | Test geometry thickness, roughness and refraction under the chosen light and display transform. |
| Paper impact burst | Crease or disrupt the silhouette first, then move oversized flecks on a few arcs. | Break shadow and contact first. Use separate motion rates for fragments and fine material. |

Hybrid styles work when the materials have a relationship. For clay and ink, clay can supply fixed mass and the ink can reveal fleeting thought. For chrome and charcoal, one surface can reflect while the other absorbs. Decide which material owns the focal event and how the handoff reads. Document the one property that stays consistent if you switch renderers.

Review at 100% for edge and texture defects, at phone size for hierarchy, and in real-time playback for crawl, flicker, and unwanted softening. Capture the failure frame and the pass responsible. If hardware or editor restrictions force a simplification, choose the simpler surface that still expresses the concept.
