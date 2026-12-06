# VLSM (Variable Length Subnet Masking)

VLSM allows different subnet sizes to be used within one address block. This reduces address waste compared with assigning every subnet the same size.

## Planning approach
1. List each required subnet and its host requirement.
2. Include network and broadcast requirements where applicable.
3. Sort requirements from largest to smallest.
4. Choose the smallest suitable prefix for each requirement.
5. Allocate non-overlapping address ranges, respecting subnet boundaries.
6. Verify network, broadcast, and usable ranges.

## Example concept
A department needing many hosts should receive a larger subnet than a small point-to-point segment.

## Validation checklist
- No subnet overlaps another.
- Every subnet starts on a valid boundary.
- Each subnet has enough addresses.
- The allocated ranges stay inside the original address block.

Practise calculations on paper before applying an addressing plan to a real network.
