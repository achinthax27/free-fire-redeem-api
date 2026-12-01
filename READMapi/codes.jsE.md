module.exports = (req, res) => {
  res.setHeader("Access-Control-Allow-Origin", "*");

  res.status(200).json({
    success: true,
    website: "FREE FIRE REDEEM TODAY",
    region: "Singapore",
    lastUpdated: new Date().toISOString(),
    totalCodes: 0,
    codes: []
  });
};
