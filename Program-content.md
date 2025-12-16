Program content is structured hierarchically, with each set comprising individual courses, training frameworks, or additional nested sets.

A program is marked as complete when the allocated user successfully completes the top-level set.

![Program content](img_program_content.png)

## Program item types

### Course items

Program users are automatically enrolled in all program courses. However, course enrollments remain suspended until the program begins or sequencing rules permit access.

> [!WARNING]
> Modifying the program structure after users have been allocated may lead to unexpected enrollment behavior or inconsistencies in course access.
> 
> Unallocating a user from a program and allocating them again may result in the loss of their course data due to automatic unenrollment.

### Item sets

Completion of a set can follow one of the following criteria:
- **All in any order**: All set items must be completed, but the order does not matter.
- **All in order**: All set items must be completed in a specified sequence - next course access is enabled after previous item is completed.
- **At least X**: A minimum number of items must be completed to complete a set.
- **Minimum X points**: A minimum item point threshold must be achieved to complete a set.

### Training items

Note that _Training credits_ are a separate concept from _Program item points_.

To use credits as items in programs you need to install [Training credits](https://github.com/mutms/moodle-tool_mutrain) plugin.

Training items are designed for scenarios where users are **_already enrolled_** in a large number of optional courses, or when self-enrolment is enabled in optional courses. The training framework enables you to define the total number of training credits required for users to complete a specific program item.

One key advantage of using training credits is that users are not automatically enrolled in courses. This is especially valuable when managing a large catalog of optional courses, allowing users to choose their own learning path based on personal interests or program requirements.
