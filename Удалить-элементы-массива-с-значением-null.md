$doctor_working = array_filter($doctor_working, function($value) {
  return $value !== "null";
});