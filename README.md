# fiji-mobie

Container image for [Fiji](https://imagej.net/software/fiji/), an image processing distribution based on ImageJ, with the [MoBIE](https://mobie.github.io/) plugin installed for viewing and sharing multi-modal volume imaging data. Since November 2026, images also include the BigVolumeBrowser for use with MoBIE as well as the MorphoLibJ morphology methods and plugins from INRA-IJPB Modeling and Digital Imaging lab.

- User documentation for container: [rosalindfranklininstitute.github.io/volume-em-container-documentation](https://rosalindfranklininstitute.github.io/volume-em-container-documentation/software/fiji/)
- MoBIE documentation: [mobie.github.io](https://mobie.github.io/)
- MorphoLibj: [imagej.net/plugins/morpholibj](https://imagej.net/plugins/morpholibj)

Images are published at [quay.io/rosalindfranklininstitute/fiji-mobie](https://quay.io/repository/rosalindfranklininstitute/fiji-mobie).

If you notice a problem or have a suggestion for the container builds, please [open an issue](https://github.com/rosalindfranklininstitute/fiji-mobie/issues).

## Tags
Images are tagged with the build date, e.g., `fiji-mobie:20261127`, with `latest` typically used to indicate the most recent tested build. 
 Since November 2026, images are built using the **stable** release branch of fiji, for reliable compatability between plugins. In addition, a `-vgl`
tag was introduced for a build with VritualGL, for hardware accelerated rendering in some plugins (e.g. BigVolumeBrowser).

## Building a new image

In **Actions** run the **Build Fiji-MoBIE container image and publish to Quay.io** flow, checking **latest** if you want the image to be tagged with `latest`.

To build locally, use `docker build --no-cache .`, otherwise cached layers may contain an older Fiji.

### Other maintenance
Occasionally, action versions in the GitHub workflow may need updating.

## Image verification and metadata

Images are signed in the build workflow using [cosign](https://docs.sigstore.dev/cosign/) keyless signing. To verify the `20261029` tag, for example:
```bash
cosign verify quay.io/rosalindfranklininstitute/fiji-mobie:20261029 \
  --certificate-identity https://github.com/rosalindfranklininstitute/fiji-mobie/.github/workflows/build-publish.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```
Note a signature shows who built the image, not that Fiji, MoBIE or the Ubuntu packages are trustworthy.

Each image also carries build provenance and a software bill of materials (SBOM), which can be read with:
```bash
docker buildx imagetools inspect quay.io/rosalindfranklininstitute/fiji-mobie:20261127 --format '{{ json .Provenance }}'
docker buildx imagetools inspect quay.io/rosalindfranklininstitute/fiji-mobie:20261127 --format '{{ json .SBOM }}'
```

The SBOM lists the Java libraries in Fiji as well as the Ubuntu packages, so it can be used to find the versions in an image, e.g. for MoBIE and ImageJ:

```bash
docker buildx imagetools inspect quay.io/rosalindfranklininstitute/fiji-mobie:20261127 --format '{{ json .SBOM }}' \
  | jq -r '.SPDX.packages[] | select(.name | test("^(mobie-viewer-fiji|
```

## Licence information

The container image and Fiji are licensed under a GNU General Public License v3. ImageJ2 core and MoBIE are licensed under BSD-2-Clause license, and MorphoLibJ under a GNU General Public License. Other bundled components may have different licenses; see `/opt/Fiji/licenses`.
