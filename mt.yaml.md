You typically will provide a mt.yaml file in each of your package and program directories of the monorepo.

The mt.yaml file provides hints 

tall.dart:11:30: Error: The getter 'keys' isn't defined for the class 'ProjectOptions'.
 - 'ProjectOptions' is from 'package:mt/mt_yaml.dart' ('lib/mt_yaml.dart').
Try correcting the name to the name of an existing getter, or defining a getter or field named 'keys'.
    print('mt_yaml ${mt_yaml.keys}');
                             ^^^^
 ✘ mschwartz@yyz  ~/github/ModusCreate/dart-mt   main ●  dart run bin/mt.dart install

u