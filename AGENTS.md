# Nobody fork

A browser portrait engine based on EddizEge/nobody. Read README.md and THIRD_PARTY_NOTICES.md for provenance. Use npm ci, npm run dev, npm run typecheck and npm run build. The optional offline tools under tools/portrait need Node 22.18+ and a separate Python environment.

This repo is public. Keep personal photos, reference portraits, landmark arrays, fit coefficients, derived meshes, private builds and all credentials outside this checkout. Only use the upstream docs/ages.jpg or synthetic fixtures in public tests. Do not send images to services or commit generated portraits. Keep vertex indices, UV seams and the age-58 reference consistent between the CPU and GPU paths.

TODO: Validate individual appearance layers separately from the geometry fit.
