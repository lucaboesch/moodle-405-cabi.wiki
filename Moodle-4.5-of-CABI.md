## Aim

The aim of this repository is having a Moodle 4.5 with the extensions brought in by https://tracker.moodle.org/browse/MDL-83985 "Increase activity name database field length beyond 254 characters" that would otherwise only be released with Moodle 5.1 in October 2025 (or Moodle 5.3 LTS in October 2026 for an institution that sticks to LTS releases).

It allows for wider usage of multilanguage, since critical otherwise smaller database fields holding only up to 255 characters are increased.

This work is commissioned by [CABI](https://www.cabi.org) (Centre for Agriculture and Bioscience International) and forms the base for [academy.cabi.org](https://academy.cabi.org).

## Version number

The version number is at one digit higher than the actual Moodle Minor version. E.g. if Moodle 4.5.5 is released with 2024100705.00, Moodle 4.5.5 for CABI should be 2024100706.00.
The release shall then be called '4.5.5 for CABI (Build: 20250610)' having as build the day of delivery.

## Testing

The 'Site administration' ➔ 'Reports' ➔ 'Performance overview' ➔ 'Database schema check' in Moodle Administration makes sure that the corresponding table definitions and effective tables do match. It should yield 'Database schema is correct'. The code base is checked upon this on every update.
