import type { TAssetInfo } from '../types'

// Strip thousands separators from quoted numeric strings, e.g. "50,000,074" -> "50000074".
// The previous regex only handled a single separator group, so values with
// two or more separators (e.g. GeneralIndex "50,000,074") were never sanitized.
const sanitizeLocation = (location: string): string =>
  location.replace(/"(\d[\d,]*)"/g, (_match, num: string) => `"${num.replace(/,/g, '')}"`)

export const compareLocations = (input: string, asset: TAssetInfo): boolean => {
  const sanitizedInput = sanitizeLocation(input)
  const assetMLStr = JSON.stringify(asset.location)

  const sanitizedAssetMLStr = sanitizeLocation(assetMLStr)

  return (
    // Compare sanitized input with sanitized asset values
    sanitizedInput === sanitizedAssetMLStr ||
    // Compare original input with sanitized asset values
    input === sanitizedAssetMLStr ||
    // Compare original input with original asset values
    input === assetMLStr ||
    // Compare sanitized input with original asset values
    sanitizedInput === assetMLStr
  )
}
