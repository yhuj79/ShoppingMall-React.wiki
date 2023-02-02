Welcome to the ShoppingMall-React wiki!
/*!
 * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *
 * LogoImage is licensed under the Creative Commons Attribution-Share Alike 4.0 International license.
 * https://seeklogo.com/vector-logo/5123/air-jordan
 * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *
 */
import React from "react";
import styled from "styled-components";
import { Link } from "react-router-dom";
import SearchIcon from "@material-ui/icons/Search";
import ShoppingBasket from "@material-ui/icons/ShoppingBasket";
import LogoImage from "./image/LogoImage.jpg";
import { useStateValue } from "./StateProvider";
import { auth } from "./Firebase";

function Header() {
  // eslint-disable-next-line no-unused-vars
  const [{ basket, user }, dispatch] = useStateValue();
  const handleAuthentication = () => {
    if (user) {
      auth.signOut(); // firebase method
    }
  };

  return (
    <HeaderDiv>
      <Link to="/">
        <img alt="" className="header_logo" src={LogoImage} />
      </Link>
      <div className="header_search">
        <input className="header_searchInput" type="text" />
        <SearchIcon className="header_searchIcon" />
      </div>
      <div className="header_nav">
        <div className="header_opti